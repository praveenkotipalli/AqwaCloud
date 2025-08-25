# AquaCloud Technical Architecture

## Overview

AquaCloud is built on a microservices architecture leveraging Microsoft Azure cloud services to provide a secure, scalable, and reliable data transfer platform. The system is designed with security as the utmost priority, featuring end-to-end encryption, zero-knowledge architecture, and enterprise-grade security measures.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT APPLICATIONS                      │
├─────────────────────────────────────────────────────────────────┤
│  Web App (React) │ Mobile (React Native) │ Desktop (Electron)  │
└─────────────────────────────────────────────────────────────────┘
                                    │
                    ┌─────────────────────────────────┐
                    │         API GATEWAY             │
                    │    Azure Application Gateway    │
                    └─────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  AUTH SERVICE   │    │ TRANSFER ENGINE │    │ CLOUD INTEGRATION│
│ Azure AD B2C    │    │ Azure Functions │    │ Azure Functions │
└─────────────────┘    └─────────────────┘    └─────────────────┘
        │                           │                           │
        └───────────────────────────┼───────────────────────────┘
                                    │
                    ┌─────────────────────────────────┐
                    │         DATA LAYER              │
                    │  Azure SQL DB │ Azure Blob      │
                    │  Azure Redis  │ Azure Key Vault │
                    └─────────────────────────────────┘
```

## Core System Components

### 1. Authentication Service
- **Technology**: Azure Active Directory B2C
- **Features**: OAuth 2.0, Multi-factor authentication, Social login
- **Security**: Token-based authentication with Azure Key Vault integration

### 2. Transfer Engine
- **Technology**: Azure Functions with Node.js
- **Features**: 
  - Pause/Resume functionality
  - Progress tracking
  - Error handling and retry logic
  - Transfer state management
- **Components**:
  - `transfer_controller`: Main transfer orchestration
  - `pause_resume_handler`: Pause/resume logic
  - `progress_tracker`: Real-time progress updates
  - `error_handler`: Error recovery and retry mechanisms

### 3. Cloud Integration Service
- **Technology**: Azure Functions with Node.js
- **Features**:
  - API integrations for cloud platforms
  - Browser automation for web-based platforms
  - Protocol support for FTP/SFTP
- **Supported Platforms**:
  - **API Systems**: iCloud, Dropbox, Google Drive, Google Photos, OneDrive, Box, Amazon S3, Google Cloud Storage, Azure Blob Storage
  - **Web Systems**: Samsung Cloud, iCloud web interface
  - **Protocol Systems**: Custom FTP/SFTP servers

### 4. Notification Service
- **Technology**: Azure Functions with Azure Communication Services
- **Features**:
  - WhatsApp Business API integration
  - SMS notifications via Azure Communication Services
  - Email notifications via SendGrid
  - Real-time status updates

## Azure Infrastructure Services

### Compute Services
```json
{
  "compute_services": {
    "azure_kubernetes_service": {
      "purpose": "container_orchestration",
      "features": ["auto_scaling", "load_balancing", "high_availability"],
      "node_pools": ["system_pool", "user_pool", "batch_pool"]
    },
    "azure_functions": {
      "purpose": "serverless_compute",
      "functions": [
        "transfer_controller",
        "pause_resume_handler", 
        "cloud_integration",
        "notification_service",
        "authentication_handler"
      ],
      "triggers": ["http", "timer", "queue", "blob"]
    },
    "azure_app_service": {
      "purpose": "web_application_hosting",
      "features": ["auto_scaling", "ssl_termination", "custom_domains"]
    }
  }
}
```

### Storage Services
```json
{
  "storage_services": {
    "azure_sql_database": {
      "purpose": "primary_database",
      "tables": [
        "users",
        "transfers", 
        "transfer_logs",
        "transfer_checkpoints",
        "sessions",
        "session_transfers",
        "authentication_tokens",
        "system_configurations"
      ],
      "features": ["geo_replication", "backup_retention", "encryption_at_rest"]
    },
    "azure_blob_storage": {
      "purpose": "file_storage",
      "containers": [
        "user_files",
        "temporary_files", 
        "checkpoint_files",
        "backup_files",
        "system_files"
      ],
      "features": ["geo_redundancy", "lifecycle_management", "encryption"]
    },
    "azure_cache_redis": {
      "purpose": "caching_and_session_storage",
      "features": ["session_storage", "transfer_state_cache", "authentication_cache"],
      "data_types": ["strings", "hashes", "lists", "sets"]
    },
    "azure_key_vault": {
      "purpose": "secrets_and_key_management",
      "secrets": ["api_keys", "oauth_tokens", "encryption_keys", "certificates"],
      "features": ["access_control", "audit_logging", "key_rotation"]
    }
  }
}
```

### Networking Services
```json
{
  "networking_services": {
    "azure_virtual_network": {
      "purpose": "network_isolation",
      "subnets": ["aks_subnet", "app_gateway_subnet", "functions_subnet"],
      "features": ["network_security_groups", "service_endpoints"]
    },
    "azure_application_gateway": {
      "purpose": "load_balancing_and_waf",
      "features": ["ssl_termination", "web_application_firewall", "url_routing"],
      "ssl_certificates": ["wildcard_certificate", "custom_domains"]
    },
    "azure_front_door": {
      "purpose": "global_load_balancing_and_cdn",
      "features": ["global_load_balancing", "content_delivery", "ddos_protection"]
    }
  }
}
```

### Security Services
```json
{
  "security_services": {
    "azure_active_directory_b2c": {
      "purpose": "user_authentication",
      "features": ["oauth_2.0", "social_login", "multi_factor_auth"],
      "identity_providers": ["microsoft", "google", "facebook", "apple"]
    },
    "azure_key_vault": {
      "purpose": "secrets_management",
      "features": ["key_encryption", "certificate_management", "secret_storage"],
      "access_control": ["rbac", "access_policies"]
    },
    "azure_sentinel": {
      "purpose": "security_monitoring",
      "features": ["threat_detection", "incident_response", "security_analytics"]
    }
  }
}
```

## Data Models

### Core Database Schema

#### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    subscription_tier VARCHAR(50) DEFAULT 'free',
    storage_quota BIGINT DEFAULT 5368709120, -- 5GB
    used_storage BIGINT DEFAULT 0
);
```

#### Transfers Table
```sql
CREATE TABLE transfers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    session_id UUID REFERENCES sessions(id),
    source_system VARCHAR(100) NOT NULL,
    target_system VARCHAR(100) NOT NULL,
    source_path TEXT NOT NULL,
    target_path TEXT NOT NULL,
    file_name VARCHAR(500) NOT NULL,
    file_size BIGINT,
    file_type VARCHAR(100),
    status VARCHAR(50) DEFAULT 'pending',
    progress INTEGER DEFAULT 0,
    bytes_transferred BIGINT DEFAULT 0,
    total_bytes BIGINT,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    paused_at TIMESTAMP,
    paused_by_user BOOLEAN DEFAULT FALSE,
    resume_point BIGINT DEFAULT 0,
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    encryption_key_id VARCHAR(255),
    checksum VARCHAR(255)
);
```

#### Transfer Logs Table
```sql
CREATE TABLE transfer_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transfer_id UUID REFERENCES transfers(id),
    log_level VARCHAR(20) NOT NULL,
    message TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB
);
```

#### Transfer Checkpoints Table
```sql
CREATE TABLE transfer_checkpoints (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transfer_id UUID REFERENCES transfers(id),
    checkpoint_position BIGINT NOT NULL,
    checkpoint_data JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_valid BOOLEAN DEFAULT TRUE
);
```

#### Sessions Table
```sql
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    name VARCHAR(255),
    description TEXT,
    source_system VARCHAR(100),
    target_system VARCHAR(100),
    status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_accessed TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    settings JSONB,
    template_id UUID
);
```

#### Session Transfers Table
```sql
CREATE TABLE session_transfers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES sessions(id),
    transfer_id UUID REFERENCES transfers(id),
    order_index INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## API Design

### Transfer Management API

#### Create Transfer
```http
POST /api/v1/transfers
Content-Type: application/json

{
  "session_id": "uuid",
  "source_system": "dropbox",
  "target_system": "google_drive",
  "source_path": "/documents/file.pdf",
  "target_path": "/backup/file.pdf",
  "file_name": "file.pdf",
  "file_size": 1048576,
  "encryption_key_id": "key-uuid"
}
```

#### Pause Transfer
```http
POST /api/v1/transfers/{id}/pause
Content-Type: application/json

{
  "reason": "user_requested",
  "resume_point": 524288
}
```

#### Resume Transfer
```http
POST /api/v1/transfers/{id}/resume
Content-Type: application/json

{
  "resume_point": 524288
}
```

#### Get Transfer Status
```http
GET /api/v1/transfers/{id}/status
```

### Session Management API

#### Create Session
```http
POST /api/v1/sessions
Content-Type: application/json

{
  "name": "Backup Session",
  "description": "Daily backup to Google Drive",
  "source_system": "dropbox",
  "target_system": "google_drive",
  "settings": {
    "auto_resume": true,
    "notification_preferences": ["whatsapp", "email"]
  }
}
```

#### Get User Sessions
```http
GET /api/v1/sessions
Authorization: Bearer {token}
```

#### Update Session
```http
PUT /api/v1/sessions/{id}
Content-Type: application/json

{
  "name": "Updated Session Name",
  "settings": {
    "auto_resume": false
  }
}
```

## Security Framework

### Encryption Strategy
```json
{
  "encryption_layers": {
    "client_side_encryption": {
      "algorithm": "AES-256-GCM",
      "key_derivation": "PBKDF2",
      "key_storage": "azure_key_vault",
      "scope": "all_user_data"
    },
    "transport_encryption": {
      "protocol": "TLS_1.3",
      "certificates": "wildcard_ssl_certificates",
      "scope": "all_network_communications"
    },
    "storage_encryption": {
      "algorithm": "AES-256",
      "key_management": "azure_key_vault",
      "scope": "all_stored_data"
    }
  }
}
```

### Authentication Flow
```json
{
  "authentication_flow": {
    "step_1": "user_credentials_validation",
    "step_2": "multi_factor_authentication",
    "step_3": "token_generation",
    "step_4": "session_creation",
    "step_5": "access_control_enforcement"
  },
  "token_management": {
    "access_token_lifetime": "1_hour",
    "refresh_token_lifetime": "30_days",
    "token_storage": "azure_key_vault",
    "token_rotation": "automatic"
  }
}
```

### Access Control
```json
{
  "access_control": {
    "role_based_access": {
      "user": "basic_transfer_operations",
      "premium_user": "advanced_features",
      "admin": "system_management"
    },
    "resource_based_access": {
      "user_data_isolation": "strict_user_data_separation",
      "session_isolation": "session_specific_access",
      "transfer_isolation": "transfer_specific_access"
    }
  }
}
```

## Pause/Resume Implementation

### State Management
```json
{
  "pause_resume_state": {
    "transfer_state": {
      "status": "paused|active|completed|failed",
      "progress": "percentage_complete",
      "bytes_transferred": "total_bytes_transferred",
      "resume_point": "byte_position_to_resume_from",
      "checkpoint_data": "serialized_transfer_state"
    },
    "session_state": {
      "active_transfers": "list_of_active_transfers",
      "paused_transfers": "list_of_paused_transfers",
      "session_settings": "session_specific_settings"
    }
  }
}
```

### Checkpoint System
```json
{
  "checkpoint_system": {
    "checkpoint_frequency": "every_5mb_transferred",
    "checkpoint_storage": "azure_blob_storage",
    "checkpoint_validation": "checksum_verification",
    "checkpoint_cleanup": "automatic_cleanup_after_completion"
  }
}
```

## Performance Optimization

### Caching Strategy
```json
{
  "caching_layers": {
    "application_cache": {
      "technology": "azure_cache_redis",
      "cache_items": ["user_sessions", "transfer_states", "authentication_tokens"],
      "ttl": "session_based_ttl"
    },
    "cdn_cache": {
      "technology": "azure_front_door",
      "cache_items": ["static_assets", "api_responses"],
      "ttl": "1_hour_to_24_hours"
    }
  }
}
```

### Scalability Features
```json
{
  "scalability": {
    "auto_scaling": {
      "aks_cluster": "horizontal_pod_autoscaling",
      "azure_functions": "consumption_plan_scaling",
      "database": "azure_sql_elastic_pool"
    },
    "load_balancing": {
      "global": "azure_front_door",
      "regional": "azure_application_gateway",
      "service": "kubernetes_service_load_balancer"
    }
  }
}
```

## Monitoring and Observability

### Application Monitoring
```json
{
  "monitoring": {
    "azure_monitor": {
      "metrics": ["transfer_success_rate", "response_times", "error_rates"],
      "alerts": ["high_error_rate", "service_unavailable", "security_breach"]
    },
    "application_insights": {
      "telemetry": ["user_actions", "performance_metrics", "dependency_tracking"],
      "logging": ["structured_logs", "exception_tracking", "custom_events"]
    },
    "log_analytics": {
      "log_collection": ["system_logs", "security_logs", "audit_logs"],
      "querying": ["kusto_queries", "dashboard_creation", "alerting"]
    }
  }
}
```

### Security Monitoring
```json
{
  "security_monitoring": {
    "azure_sentinel": {
      "threat_detection": ["anomaly_detection", "threat_intelligence", "incident_response"],
      "compliance": ["gdpr_compliance", "ccpa_compliance", "soc2_compliance"]
    },
    "azure_key_vault": {
      "audit_logging": ["key_operations", "access_attempts", "policy_changes"],
      "monitoring": ["key_usage", "access_patterns", "security_alerts"]
    }
  }
}
```

## Disaster Recovery

### Backup Strategy
```json
{
  "backup_strategy": {
    "database_backup": {
      "frequency": "daily_full_backup",
      "retention": "30_days",
      "geo_replication": "cross_region_backup"
    },
    "file_backup": {
      "frequency": "continuous_backup",
      "retention": "90_days",
      "geo_replication": "azure_storage_geo_redundancy"
    },
    "configuration_backup": {
      "frequency": "on_change_backup",
      "retention": "1_year",
      "storage": "azure_key_vault_backup"
    }
  }
}
```

### Recovery Procedures
```json
{
  "recovery_procedures": {
    "rto_targets": {
      "critical_systems": "4_hours",
      "non_critical_systems": "24_hours"
    },
    "rpo_targets": {
      "database": "1_hour",
      "file_storage": "15_minutes"
    },
    "recovery_steps": [
      "infrastructure_restoration",
      "database_restoration", 
      "application_deployment",
      "data_validation",
      "service_verification"
    ]
  }
}
```

This comprehensive technical architecture provides a solid foundation for building a secure, scalable, and reliable data transfer platform that meets all the business requirements while maintaining the highest standards of security and performance. 