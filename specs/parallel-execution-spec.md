# Attractor Parallel Execution Specification

This document defines the parallel execution model for Attractor pipelines, addressing the critical limitation in the base specifications.

## 1. Parallel Execution Architecture

### 1.1 Execution Graph Model
Extend the DOT model to explicitly declare parallel execution:

```typescript
interface ParallelNode extends Node {
  type: 'parallel';
  strategy: ParallelStrategy;
  maxConcurrency: number;
  timeout: number;
  retryPolicy: RetryPolicy;
}

enum ParallelStrategy {
  // Execute all nodes in parallel
  ALL = 'all',
  // Execute until first success
  RACE = 'race',
  // Execute with fan-out pattern
  FAN_OUT = 'fan_out',
  // Execute with load balancing
  LOAD_BALANCE = 'load_balance'
}
```

### 1.2 Dependency Analysis
Automatically detect and validate parallel dependencies:

```typescript
class DependencyAnalyzer {
  analyzeParallelConflicts(nodes: Node[]): AnalysisResult {
    const conflicts: ParallelConflict[] = [];

    // Check data dependencies
    nodes.forEach(node => {
      const inputs = this.getInputDependencies(node);
      const outputs = this.getOutputDependencies(node);

      // Find conflicting read/write patterns
      const conflicts = this.findDataConflicts(inputs, outputs, nodes);
      conflicts.push(...conflicts);
    });

    return { valid: conflicts.length === 0, conflicts };
  }

  private findDataConflicts(inputs: Dependency[], outputs: Dependency[], allNodes: Node[]): ParallelConflict[] {
    const conflicts: ParallelConflict[] = [];

    // Check for overlapping file accesses
    for (const input of inputs) {
      for (const output of outputs) {
        if (this.overlaps(input, output)) {
          conflicts.push({
            type: 'data_race',
            input: input.id,
            output: output.id,
            severity: 'high'
          });
        }
      }
    }

    return conflicts;
  }
}
```

## 2. Concurrency Control

### 2.1 Thread Pool Management
Implement thread-safe execution with proper concurrency control:

```typescript
interface ThreadPool {
  maxThreads: number;
  currentThreads: number;
  queue: ExecutionTask[];
  active: Map<string, ExecutionTask>;

  async execute(task: ExecutionTask): Promise<ExecutionResult> {
    // Check thread availability
    if (this.currentThreads >= this.maxThreads) {
      await this.queue.push(task);
      return this.waitForSlot(task);
    }

    // Execute immediately
    this.currentThreads++;
    this.active.set(task.id, task);

    try {
      const result = await this.runTask(task);
      return result;
    } finally {
      this.cleanup(task);
    }
  }

  private async runTask(task: ExecutionTask): Promise<ExecutionResult> {
    // Create isolated execution context
    const context = await this.createExecutionContext(task);

    // Run with timeout
    const timeout = task.timeout || DEFAULT_TIMEOUT;
    const result = await Promise.race([
      this.executeInContext(task, context),
      this.createTimeout(timeout)
    ]);

    return result;
  }
}
```

### 2.2 Work Stealing Algorithm
Implement work stealing for load balancing:

```typescript
class WorkStealingScheduler {
  private workers: Worker[] = [];
  private workQueue: Task[] = [];
  private stealInterval = 1000; // Check for work every second

  constructor(numWorkers: number) {
    for (let i = 0; i < numWorkers; i++) {
      this.workers.push(new Worker(this.createWorkerHandler()));
    }

    // Start work stealing
    setInterval(() => this.stealWork(), this.stealInterval);
  }

  private async stealWork(): Promise<void> {
    // Find workers with work
    const availableWorkers = this.workers.filter(w => w.hasTasks());

    if (availableWorkers.length === 0) return;

    // Find workers needing work
    const busyWorkers = this.workers.filter(w => w.isIdle());

    if (busyWorkers.length === 0) return;

    // Steal half the work
    const stolenTasks: Task[] = [];
    for (const worker of availableWorkers) {
      const tasks = worker.getTasks();
      const stealCount = Math.ceil(tasks.length / 2);
      const stolen = worker.removeTasks(stealCount);
      stolenTasks.push(...stolen);
    }

    // Distribute stolen work
    busyWorkers.forEach(worker => {
      const assignCount = Math.floor(stolenTasks.length / busyWorkers.length);
      worker.assignTasks(stolenTasks.splice(0, assignCount));
    });

    // Assign remaining tasks
    busyWorkers[0].assignTasks(stolenTasks);
  }
}
```

## 3. State Management for Parallel Execution

### 3.1 Atomic State Updates
Ensure thread-safe state updates:

```typescript
class AtomicStateManager {
  private state: Map<string, any> = new Map();
  private locks: Map<string, Promise<void>> = new Map();

  async atomicUpdate(key: string, updateFn: (current: any) => any): Promise<any> {
    // Acquire lock
    const lockKey = `lock:${key}`;
    let lock = this.locks.get(lockKey);

    if (!lock) {
      lock = this.createLock();
      this.locks.set(lockKey, lock);
    }

    await lock;

    try {
      const currentValue = this.state.get(key);
      const newValue = updateFn(currentValue);
      this.state.set(key, newValue);
      return newValue;
    } finally {
      this.releaseLock(lockKey);
    }
  }

  private async createLock(): Promise<void> {
    // Implementation using Mutex or similar
    return new Promise<void>(resolve => {
      setTimeout(() => resolve(), 0);
    });
  }
}
```

### 3.2 Conflict Resolution
Implement conflict resolution for concurrent operations:

```typescript
interface ConflictResolution {
  strategy: 'last-write-wins' | 'merge' | 'fail' | 'version';
  version?: number;
  mergeStrategy?: (values: any[]) => any;
}

class ConflictResolver {
  async resolveConflicts(conflicts: Conflict[]): Promise<ResolutionResult> {
    const results: ResolutionResult = {
      resolved: [],
      failed: [],
      conflicts: []
    };

    for (const conflict of conflicts) {
      switch (conflict.resolution.strategy) {
        case 'last-write-wins':
          const winner = this.determineLastWrite(conflict.operations);
          results.resolved.push(winner);
          break;

        case 'merge':
          const merged = this.mergeValues(conflict.operations);
          results.resolved.push(merged);
          break;

        case 'version':
          const versioned = await this.handleVersionConflict(conflict);
          results.resolved.push(versioned);
          break;

        case 'fail':
          results.failed.push(conflict);
          break;
      }
    }

    return results;
  }
}
```

## 4. Pipeline Optimization

### 4.1 DAG Optimization
Optimize pipeline execution by analyzing dependencies:

```typescript
class PipelineOptimizer {
  optimize(graph: PipelineGraph): OptimizedGraph {
    // Topological sort for dependency order
    const sorted = this.topologicalSort(graph);

    // Identify parallelizable sections
    const parallelSections = this.findParallelSections(sorted);

    // Schedule execution
    const schedule = this.createExecutionSchedule(parallelSections);

    return {
      original: graph,
      optimized: schedule,
      parallelism: this.calculateParallelism(parallelSections)
    };
  }

  private findParallelSections(nodes: Node[]): ParallelSection[] {
    const sections: ParallelSection[] = [];
    const currentSection: Node[] = [];

    for (const node of nodes) {
      if (this.canRunInParallel(node, currentSection)) {
        currentSection.push(node);
      } else {
        sections.push({ nodes: [...currentSection] });
        currentSection.length = 0;
        currentSection.push(node);
      }
    }

    if (currentSection.length > 0) {
      sections.push({ nodes: currentSection });
    }

    return sections;
  }
}
```

### 4.2 Memory Management
Implement efficient memory management for parallel execution:

```typescript
class MemoryManager {
  private memoryLimits: Map<string, number> = new Map();
  private currentUsage: number = 0;
  private maxMemory: number;

  constructor(maxMemory: number) {
    this.maxMemory = maxMemory;
  }

  async allocate(taskId: string, size: number): Promise<boolean> {
    // Check available memory
    if (this.currentUsage + size > this.maxMemory) {
      // Try to free some memory
      const freed = await this.freeMemory(size);
      if (!freed) {
        return false;
      }
    }

    // Allocate memory
    this.memoryLimits.set(taskId, size);
    this.currentUsage += size;
    return true;
  }

  private async freeMemory(required: number): Promise<boolean> {
    // Clean up completed tasks
    const completed = this.getCompletedTasks();
    let totalFreed = 0;

    for (const task of completed) {
      const size = this.memoryLimits.get(task.id) || 0;
      this.memoryLimits.delete(task.id);
      totalFreed += size;

      if (totalFreed >= required) {
        return true;
      }
    }

    return false;
  }
}
```

## 5. Fault Tolerance

### 5.1 Retry Mechanisms
Enhanced retry mechanisms for parallel tasks:

```typescript
interface RetryConfig {
  maxAttempts: number;
  backoff: BackoffStrategy;
  retryConditions: (error: Error) => boolean;
  circuitBreaker?: CircuitBreakerConfig;
}

class ParallelTaskExecutor {
  private retryQueue: RetryItem[] = [];
  private activeRetries: Map<string, Promise<void>> = new Map();

  async executeWithRetry(task: Task, config: RetryConfig): Promise<ExecutionResult> {
    let attempt = 0;

    while (attempt < config.maxAttempts) {
      try {
        return await this.executeTask(task);
      } catch (error) {
        attempt++;

        // Check if we should retry
        if (!config.retryConditions(error) || attempt >= config.maxAttempts) {
          throw error;
        }

        // Calculate backoff
        const delay = config.backoff.calculate(attempt);

        // Schedule retry
        await this.scheduleRetry(task, delay, config, attempt);
      }
    }

    throw new Error('Max retry attempts exceeded');
  }

  private async scheduleRetry(task: Task, delay: number, config: RetryConfig, attempt: number): Promise<void> {
    const retryKey = `${task.id}:${attempt}`;

    if (this.activeRetries.has(retryKey)) {
      return this.activeRetries.get(retryKey)!;
    }

    const retryPromise = new Promise<void>(async (resolve) => {
      setTimeout(() => {
        this.executeWithRetry(task, config).then(resolve);
      }, delay);
    });

    this.activeRetries.set(retryKey, retryPromise);
    return retryPromise;
  }
}
```

### 5.2 Circuit Breaker Pattern
Implement circuit breaker for cascading failures:

```typescript
interface CircuitBreakerState {
  state: 'closed' | 'open' | 'half-open';
  failures: number;
  lastFailure: number;
  timeout: number;
  failureThreshold: number;
  recoveryTimeout: number;
}

class CircuitBreaker {
  private state: CircuitBreakerState = {
    state: 'closed',
    failures: 0,
    lastFailure: 0,
    timeout: 5000,
    failureThreshold: 5,
    recoveryTimeout: 30000
  };

  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state.state === 'open') {
      if (this.shouldAttemptRecovery()) {
        return this.attemptRecovery(operation);
      }
      throw new CircuitBreakerOpenError('Circuit breaker is open');
    }

    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  private shouldAttemptRecovery(): boolean {
    return Date.now() - this.state.lastFailure > this.state.recoveryTimeout;
  }

  private async attemptRecovery<T>(operation: () => Promise<T>): Promise<T> {
    this.state.state = 'half-open';

    try {
      const result = await operation();
      this.state.state = 'closed';
      this.state.failures = 0;
      return result;
    } catch (error) {
      this.state.state = 'open';
      this.state.lastFailure = Date.now();
      throw error;
    }
  }
}
```

## 6. Metrics and Monitoring

### 6.1 Parallel Execution Metrics
Collect comprehensive metrics for parallel execution:

```typescript
interface ParallelMetrics {
  execution: {
    totalTasks: number;
    completedTasks: number;
    failedTasks: number;
    avgExecutionTime: number;
    maxExecutionTime: number;
  };
  concurrency: {
    peakConcurrency: number;
    avgConcurrency: number;
    threadUtilization: number;
  };
  memory: {
    peakMemory: number;
    avgMemory: number;
    memoryEfficiency: number;
  };
  throughput: {
    tasksPerSecond: number;
    bytesPerSecond: number;
    cpuUtilization: number;
  };
}

class MetricsCollector {
  private metrics: ParallelMetrics = {
    execution: { totalTasks: 0, completedTasks: 0, failedTasks: 0, avgExecutionTime: 0, maxExecutionTime: 0 },
    concurrency: { peakConcurrency: 0, avgConcurrency: 0, threadUtilization: 0 },
    memory: { peakMemory: 0, avgMemory: 0, memoryEfficiency: 0 },
    throughput: { tasksPerSecond: 0, bytesPerSecond: 0, cpuUtilization: 0 }
  };

  recordTask(task: Task, duration: number, memory: number): void {
    this.metrics.execution.totalTasks++;
    this.metrics.execution.completedTasks++;

    if (duration > this.metrics.execution.maxExecutionTime) {
      this.metrics.execution.maxExecutionTime = duration;
    }

    this.metrics.execution.avgExecutionTime =
      (this.metrics.execution.avgExecutionTime * (this.metrics.execution.completedTasks - 1) + duration) /
      this.metrics.execution.completedTasks;
  }

  recordConcurrency(concurrent: number): void {
    if (concurrent > this.metrics.concurrency.peakConcurrency) {
      this.metrics.concurrency.peakConcurrency = concurrent;
    }
  }
}
```

## 7. Implementation Examples

### 7.1 Basic Parallel Pipeline
```dot
digraph ParallelPipeline {
  graph [goal="Process multiple files in parallel"]

  start [shape=Mdiamond]
  end [shape=Msquare]

  // File preparation
  prepare [label="Prepare files"]

  // Parallel processing
  process1 [label="Process file 1", thread_id=1]
  process2 [label="Process file 2", thread_id=2]
  process3 [label="Process file 3", thread_id=3]

  // Results aggregation
  aggregate [label="Aggregate results"]

  // Flow
  start -> prepare
  prepare -> process1 [weight=1]
  prepare -> process2 [weight=1]
  prepare -> process3 [weight=1]
  process1 -> aggregate
  process2 -> aggregate
  process3 -> aggregate
  aggregate -> end
}
```

### 7.2 Load-Balanced Parallel Execution
```dot
digraph LoadBalancedPipeline {
  graph [goal="Process large dataset with load balancing"]

  // Data partitioning
  partition [label="Partition data"]

  // Worker pool
  worker1 [label="Worker 1", thread_id=1, max_concurrency=5]
  worker2 [label="Worker 2", thread_id=2, max_concurrency=5]
  worker3 [label="Worker 3", thread_id=3, max_concurrency=5]

  // Results collector
  collect [label="Collect results"]

  // Flow
  partition -> worker1 [weight=1]
  partition -> worker2 [weight=1]
  partition -> worker3 [weight=1]
  worker1 -> collect
  worker2 -> collect
  worker3 -> collect
}
```

## 8. Configuration

### 8.1 Parallel Execution Configuration
```yaml
parallel_execution:
  enabled: true
  max_threads: 16
  thread_pool_size: 8
  work_stealing: true
  load_balancing:
    strategy: "adaptive"
    min_tasks_per_worker: 3
    max_tasks_per_worker: 10
  memory:
    max_memory_mb: 8192
    gc_threshold: 0.8
  circuit_breaker:
    failure_threshold: 5
    recovery_timeout_ms: 30000
    timeout_ms: 5000
  metrics:
    enabled: true
    collection_interval: 1000
    retention_hours: 24
```

## 9. Migration Path

### 9.1 Backward Compatibility
- Existing sequential pipelines continue to work
- Optimize by auto-detecting parallel opportunities
- Configuration-based gradual migration

### 9.2 Performance Testing
```bash
# Test with various pipeline configurations
attractor run --parallel=true --threads=4 pipeline.dot
attractor run --parallel=true --threads=8 pipeline.dot
attractor run --parallel=true --threads=16 pipeline.dot

# Benchmark results
attractor benchmark --metrics=throughput,power pipeline.dot
```