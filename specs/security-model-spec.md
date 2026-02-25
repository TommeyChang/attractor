# Attractor Security Model Specification

This document defines the security model for the Attractor framework, addressing critical vulnerabilities identified in the base specifications.

## 1. Security Principles

### 1.1 Zero-Trust Architecture
- Assume all inputs, tools, and LLM responses are potentially malicious
- Validate and sanitize all external data
- Enforce least privilege for all operations
- Monitor and audit all actions

### 1.2 Defense in Depth
- Implement security at multiple layers
- Provide overlapping security controls
- Design for failure scenarios

## 2. Execution Environment Security

### 2.1 Resource Sandboxing
Each command execution must be contained within a resource-limited environment.

```typescript
interface ResourceLimits {
  cpuQuota: number; // Maximum CPU time in seconds
  memoryLimit: number; // Maximum memory in MB
  diskQuota: number; // Maximum disk I/O in MB
  maxProcesses: number; // Maximum concurrent processes
  networkAccess: boolean; // Allow network access
}
```

### 2.2 Implementation Requirements
- Use Linux namespaces for process isolation
- Implement cgroups for resource limiting
- Block network access unless explicitly allowed
- Read-only access to non-temporary directories
- Temp directories with automatic cleanup

### 2.3 Landlock Integration
For modern Linux systems, implement Landlock for filesystem restrictions:

```c
// Example Landlock rules
#define FILE_PATH "/workspace"
#define ACCESS_READ (1 << 0)
#define WRITE_ACCESS (1 << 1)

struct landlock_rule_file rule = {
  .path = FILE_PATH,
  .access = ACCESS_READ,
  .parent = NULL,
};
```

## 3. Input Validation and Sanitization

### 3.1 DOT File Security
- Parse DOT files with strict validation
- Sanitize all node and edge attributes
- Prevent circular references
- Limit graph complexity to prevent DoS

```typescript
interface ValidatedDotFile {
  nodes: ValidatedNode[];
  edges: ValidatedEdge[];
  metadata: SecurityMetadata;
}

interface SecurityMetadata {
  maxNodes: number;
  maxDepth: number;
  timeout: number;
  allowedAttributes: string[];
}
```

### 3.2 LLM Input Sanitization
- Remove PII from prompts
- Filter environment variables
- Sanitize tool outputs
- Implement prompt injection detection

```typescript
class InputSanitizer {
  private patterns = [
    /password[:\s=]+[^\s]+/i,
    /api[_-]?key[:\s=]+[^\s]+/i,
    /secret[:\s=]+[^\s]+/i,
    /token[:\s=]+[^\s]+/i
  ];

  sanitize(input: string): SanitizedOutput {
    // Remove sensitive patterns
    let cleaned = input;
    this.patterns.forEach(pattern => {
      cleaned = cleaned.replace(pattern, '[REDACTED]');
    });

    // Detect prompt injection
    if (this.detectPromptInjection(cleaned)) {
      throw new SecurityError('Potential prompt injection detected');
    }

    return {
      content: cleaned,
      redactions: this.countRedactions(input, cleaned)
    };
  }
}
```

## 4. Capability-Based Security

### 4.1 Tool Registry
Maintain a registry of allowed tools with capabilities:

```typescript
interface ToolCapability {
  name: string;
  version: string;
  allowedOperations: ToolOperation[];
  resourceRequirements: ResourceLimits;
  sandboxConfig: SandboxConfig;
}

enum ToolOperation {
  FILE_READ = 'read',
  FILE_WRITE = 'write',
  NETWORK = 'network',
  PROCESS_CREATE = 'process'
}
```

### 4.2 Dynamic Capability Assignment
Tools are assigned capabilities based on:
- Node requirements
- User permissions
- Security policy
- Resource availability

```typescript
class CapabilityManager {
  async assignCapabilities(node: Node, context: ExecutionContext): Promise<CapabilityGrant> {
    const baseCapabilities = this.getBaseCapabilities(node.type);
    const userCapabilities = await this.getUserCapabilities(context.userId);
    const requiredCapabilities = this.determineRequiredCapabilities(node);

    // Intersection of all capabilities
    const granted = this.intersect([
      baseCapabilities,
      userCapabilities,
      requiredCapabilities
    ]);

    return { capabilities: granted, expiresAt: this.calculateExpiry() };
  }
}
```

## 5. Environment Security

### 5.1 Environment Variable Filtering
Enhanced environment variable management:

```typescript
interface EnvironmentFilter {
  patterns: RegExp[];
  allowlist: string[];
  denylist: string[];
  sensitiveKeys: Set<string>;

  sanitize(env: NodeJS.ProcessEnv): SanitizedEnvironment {
    const sanitized: NodeJS.ProcessEnv = {};

    Object.entries(env).forEach(([key, value]) => {
      if (this.sensitiveKeys.has(key)) {
        sanitized[key] = '[REDACTED]';
        return;
      }

      if (this.isAllowed(key)) {
        sanitized[key] = value;
      }
    });

    return sanitized;
  }
}
```

### 5.2 Secret Management Integration
Integration with secure secret stores:

```typescript
interface SecretManager {
  async getSecret(key: string, context: ExecutionContext): Promise<string> {
    // Check if user has permission
    if (!await this.hasSecretAccess(context.userId, key)) {
      throw new PermissionError('Access denied to secret');
    }

    // Retrieve from secure storage
    return await this.secureStorage.get(key);
  }

  async injectSecrets(secrets: string[], context: ExecutionContext): Promise<EnvironmentVariables> {
    const injected = new Map<string, string>();

    for (const secret of secrets) {
      const value = await this.getSecret(secret, context);
      injected.set(secret, value);
    }

    return injected;
  }
}
```

## 6. Audit and Monitoring

### 6.1 Security Event Logging
Comprehensive security event logging:

```typescript
interface SecurityEvent {
  timestamp: Date;
  eventType: SecurityEventType;
  userId: string;
  pipelineId: string;
  nodeId: string;
  action: string;
  resource: string;
  outcome: 'success' | 'failure' | 'blocked';
  metadata: Record<string, any>;
}

enum SecurityEventType {
  CAPABILITY_GRANTED = 'capability_granted',
  CAPABILITY_DENIED = 'capability_denied',
  COMMAND_EXECUTION = 'command_execution',
  NETWORK_ACCESS = 'network_access',
  FILE_ACCESS = 'file_access',
  PROMPT_INJECTION = 'prompt_injection'
}
```

### 6.2 Real-time Security Monitoring
Implement security monitoring with alerting:

```typescript
class SecurityMonitor {
  private eventBuffer: SecurityEvent[] = [];
  private alertRules: AlertRule[] = [];

  async monitor(event: SecurityEvent): Promise<void> {
    this.eventBuffer.push(event);

    // Check for alert conditions
    for (const rule of this.alertRules) {
      if (rule.matches(event)) {
        await this.triggerAlert(rule, event);
      }
    }

    // Buffer size management
    if (this.eventBuffer.length > 10000) {
      await this.flushToStorage();
    }
  }

  private triggerAlert(rule: AlertRule, event: SecurityEvent): Promise<void> {
    return this.alertService.send({
      rule: rule.name,
      severity: rule.severity,
      message: rule.message,
      event: event
    });
  }
}
```

## 7. Configuration Security

### 7.1 Secure Configuration Management
```typescript
interface SecureConfig {
  encryption: {
    enabled: boolean;
    keyRotationDays: number;
    algorithm: string;
  };
  auditing: {
    enabled: boolean;
    retentionDays: number;
    logLevel: 'info' | 'warn' | 'error';
  };
  sandboxing: {
    defaultLimits: ResourceLimits;
    strictMode: boolean;
    allowedNetworkPorts: number[];
  };
}

class SecureConfigManager {
  private config: SecureConfig;

  async load(): Promise<void> {
    // Load encrypted configuration
    const encrypted = await this.storage.get('secure-config');
    this.config = this.decrypt(encrypted);

    // Validate configuration
    this.validate(this.config);
  }

  private validate(config: SecureConfig): void {
    // Validate resource limits
    if (config.sandboxing.defaultLimits.cpuQuota < 1) {
      throw new ConfigurationError('CPU quota must be at least 1 second');
    }

    // Validate encryption settings
    if (config.encryption.enabled && !config.encryption.algorithm) {
      throw new ConfigurationError('Encryption algorithm must be specified');
    }
  }
}
```

## 8. Compliance and Standards

### 8.1 Security Compliance Mapping
- SOC 2 Type II controls
- GDPR data protection
- HIPAA compliance requirements
- PCI DSS for payment processing

### 8.2 Security Testing Requirements
- Automated vulnerability scanning
- Penetration testing schedule
- Static application security testing (SAST)
- Dynamic application security testing (DAST)
- Dependency vulnerability scanning

## 9. Implementation Guidelines

### 9.1 Secure Development Lifecycle
1. Threat modeling during design
2. Security code reviews
3. Automated testing in CI/CD
4. Regular security assessments
5. Incident response plan

### 9.2 Security Configuration Examples

#### Basic Configuration
```yaml
security:
  sandboxing:
    strict_mode: true
    default_limits:
      cpu_quota: 30
      memory_limit: 512
      disk_quota: 1024
      max_processes: 5
  auditing:
    enabled: true
    retention_days: 90
    log_level: info
  secrets:
    manager_type: vault
    vault_url: https://vault.example.com
```

#### Production Configuration
```yaml
security:
  sandboxing:
    strict_mode: true
    container_runtime: docker
    seccomp_profile: /etc/seccomp/strict.json
    allowed_network_ports: [8080, 443]
    resource_overrides:
      high_cpu_tasks:
        cpu_quota: 120
        memory_limit: 2048
  auditing:
    enabled: true
    retention_days: 365
    log_level: info
    remote_logging:
      provider: loki
      endpoint: https://logs.example.com
  encryption:
    enabled: true
    key_rotation_days: 30
    algorithm: AES-256-GCM
```

## 10. Migration Path

### 10.1 Backward Compatibility
- Existing pipelines run in legacy mode
- Gradual migration path
- Configuration override for legacy behavior

### 10.2 Upgrade Process
1. Deploy security enhancements in staging
2. Test with existing pipelines
3. Gradual rollout to production
4. Monitor security metrics
5. Full enforcement after validation