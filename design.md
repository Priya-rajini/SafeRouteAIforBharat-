# SafeRouteAI - System Design Document

## 1. System Architecture Overview

### 1.1 High-Level Architecture

SafeRouteAI follows a microservices-based architecture with the following key components:

```
┌─────────────────────────────────────────────────────────────────┐
│                        CCTV Camera Layer                         │
│              (RTSP/HTTP Streams from Traffic Cameras)            │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    Video Ingestion Service                       │
│         (Stream Management, Buffering, Preprocessing)            │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                   AI Detection Engine (Core)                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐ │
│  │ Vehicle Collision│  │ Human Posture    │  │ Incident      │ │
│  │ Detection Module │  │ Analysis Module  │  │ Verification  │ │
│  └──────────────────┘  └──────────────────┘  └───────────────┘ │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                  Severity Assessment Service                     │
│         (Injury Analysis, Damage Assessment, Scoring)            │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    Alert Management Service                      │
│      (Alert Generation, Routing, Evidence Attachment)            │
└─────┬──────────────────────┬────────────────────────┬───────────┘
      │                      │                        │
┌─────▼──────┐    ┌─────────▼─────────┐    ┌────────▼──────────┐
│   Police   │    │    Hospital       │    │   Dashboard &     │
│  Control   │    │   Emergency       │    │   Monitoring      │
│   Room     │    │   Department      │    │   Interface       │
└────────────┘    └───────────────────┘    └───────────────────┘
```

### 1.2 Architecture Principles

- **Microservices:** Loosely coupled services for scalability and maintainability
- **Event-Driven:** Asynchronous communication using message queues
- **Cloud-Native:** Containerized deployment with orchestration support
- **Real-Time Processing:** Stream processing for low-latency detection
- **Fault Tolerance:** Redundancy and automatic failover mechanisms

## 2. Component Design

### 2.1 Video Ingestion Service

**Responsibilities:**
- Connect to CCTV cameras via RTSP/HTTP protocols
- Manage multiple concurrent video streams
- Perform frame extraction and preprocessing
- Handle network interruptions and reconnection
- Buffer frames for processing pipeline

**Technology Stack:**
- FFmpeg for video stream handling
- OpenCV for frame extraction
- Redis for frame buffering
- Python/Go for service implementation

**Key Features:**
- Adaptive bitrate handling
- Frame rate normalization (15-30 FPS)
- Resolution standardization (720p minimum)
- Stream health monitoring
- Automatic reconnection logic

**Data Flow:**
```
CCTV Stream → FFmpeg Decoder → Frame Extractor → Preprocessor → Message Queue
```

### 2.2 AI Detection Engine

#### 2.2.1 Vehicle Collision Detection Module

**Algorithm Approach:**
- Object detection using YOLO v8 or similar CNN-based model
- Vehicle tracking using DeepSORT or ByteTrack
- Collision detection through trajectory analysis and IoU (Intersection over Union)
- Sudden velocity change detection
- Multi-vehicle interaction analysis

**Model Architecture:**
- Backbone: YOLOv8 or EfficientDet for vehicle detection
- Tracking: DeepSORT with Re-ID features
- Collision Classifier: Custom CNN for collision verification

**Input:** Video frames (720p+, 15+ FPS)
**Output:** Collision events with bounding boxes, vehicle IDs, collision point, timestamp

**Performance Optimization:**
- GPU acceleration (CUDA/TensorRT)
- Batch processing for multiple frames
- Model quantization for faster inference
- Frame skipping for non-critical periods

#### 2.2.2 Human Posture Analysis Module

**Algorithm Approach:**
- Human pose estimation using MediaPipe or OpenPose
- Keypoint detection (17-25 body joints)
- Posture classification (standing, sitting, lying, abnormal)
- Injury severity inference from posture patterns
- Temporal analysis for movement detection

**Model Architecture:**
- Pose Estimation: MediaPipe Pose or HRNet
- Posture Classifier: LSTM/Transformer for temporal analysis
- Injury Severity Model: Custom classifier trained on accident scenarios

**Posture Categories:**
- Normal: Standing, walking, sitting in vehicle
- Alert: Crouching, kneeling, holding body parts
- Critical: Lying motionless, abnormal limb positions, no movement

**Input:** Video frames with detected humans
**Output:** Human keypoints, posture classification, injury probability score

#### 2.2.3 Incident Verification Module

**Logic:**
- Combines vehicle collision and human posture data
- Applies rule-based filters to reduce false positives
- Temporal correlation (events within 5-second window)
- Spatial correlation (proximity of vehicles and humans)
- Confidence scoring based on multiple factors

**Verification Rules:**
1. Vehicle collision detected AND abnormal human posture → High confidence
2. Vehicle collision detected AND no humans visible → Medium confidence
3. Abnormal human posture without collision → Low confidence (possible medical emergency)
4. Near-miss without impact → Filtered out

**Output:** Verified incident with confidence score (0-100%)

### 2.3 Severity Assessment Service

**Responsibilities:**
- Analyze incident data to determine severity level
- Calculate severity score based on multiple factors
- Classify incidents into priority categories
- Estimate casualty count

**Severity Factors:**
1. **Human Injury Indicators (50% weight)**
   - Number of persons with critical postures
   - Posture abnormality score
   - Movement detection (motionless = higher severity)

2. **Vehicle Damage Indicators (30% weight)**
   - Collision impact force (estimated from velocity change)
   - Number of vehicles involved
   - Vehicle deformation (if visible)

3. **Environmental Factors (20% weight)**
   - Location (highway vs. city street)
   - Time of day
   - Weather conditions

**Severity Classification:**
- **Critical (90-100):** Multiple casualties, severe injuries, major collision
- **High (70-89):** Confirmed injuries, significant vehicle damage
- **Medium (50-69):** Minor injuries possible, moderate collision
- **Low (0-49):** No visible injuries, minor vehicle contact

**Output:** Severity level, score, estimated casualties, priority ranking

### 2.4 Alert Management Service

**Responsibilities:**
- Generate structured alerts from verified incidents
- Attach visual evidence (images/video clips)
- Determine alert recipients based on location and severity
- Route alerts through appropriate channels
- Track alert delivery status
- Handle alert acknowledgment and updates

**Alert Structure:**
```json
{
  "alert_id": "unique_identifier",
  "timestamp": "ISO8601_datetime",
  "location": {
    "camera_id": "CAM_001",
    "gps_coordinates": {"lat": 0.0, "lon": 0.0},
    "address": "Street name, City"
  },
  "severity": {
    "level": "Critical|High|Medium|Low",
    "score": 95,
    "estimated_casualties": 2
  },
  "incident_details": {
    "vehicles_involved": 2,
    "persons_detected": 3,
    "collision_type": "head-on|rear-end|side-impact",
    "injuries_detected": true
  },
  "evidence": {
    "images": ["url1", "url2"],
    "video_clip": "url",
    "duration": 30
  },
  "recipients": {
    "police_station": "PS_001",
    "hospital": "HOSP_001",
    "distance_km": 2.5
  }
}
```

**Routing Logic:**
- Police: All incidents above "Low" severity
- Hospital: Incidents with detected injuries (Medium+ severity)
- Dashboard: All incidents for monitoring

**Communication Channels:**
- REST API for integrated systems
- SMS for immediate mobile alerts
- Email for detailed reports
- WebSocket for real-time dashboard updates
- Mobile app push notifications

### 2.5 Dashboard & Monitoring Interface

**Features:**
- Real-time camera feed monitoring
- Live incident alerts with visual evidence
- Interactive map showing camera locations and incidents
- Incident history and search
- System health monitoring
- Analytics and reporting

**User Interfaces:**
1. **Control Room Dashboard**
   - Multi-camera grid view
   - Alert notification panel
   - Incident verification controls
   - Quick action buttons (dispatch, acknowledge)

2. **Mobile App**
   - Push notifications for alerts
   - Incident details view
   - Navigation to incident location
   - Status update capabilities

3. **Admin Panel**
   - Camera management
   - User management
   - System configuration
   - Performance metrics
   - Report generation

**Technology Stack:**
- Frontend: React.js with Material-UI
- Real-time: WebSocket (Socket.io)
- Maps: Google Maps API or OpenStreetMap
- Mobile: React Native or Flutter

## 3. Data Design

### 3.1 Database Schema

**Cameras Table:**
```sql
CREATE TABLE cameras (
    camera_id VARCHAR(50) PRIMARY KEY,
    location_name VARCHAR(200),
    gps_lat DECIMAL(10, 8),
    gps_lon DECIMAL(11, 8),
    stream_url VARCHAR(500),
    status ENUM('active', 'inactive', 'maintenance'),
    resolution VARCHAR(20),
    fps INT,
    created_at TIMESTAMP,
    last_active TIMESTAMP
);
```

**Incidents Table:**
```sql
CREATE TABLE incidents (
    incident_id VARCHAR(50) PRIMARY KEY,
    camera_id VARCHAR(50),
    timestamp TIMESTAMP,
    severity_level ENUM('Critical', 'High', 'Medium', 'Low'),
    severity_score INT,
    vehicles_count INT,
    persons_count INT,
    estimated_casualties INT,
    collision_type VARCHAR(50),
    verification_status ENUM('auto', 'manual_confirmed', 'false_positive'),
    location_lat DECIMAL(10, 8),
    location_lon DECIMAL(11, 8),
    created_at TIMESTAMP,
    FOREIGN KEY (camera_id) REFERENCES cameras(camera_id)
);
```

**Alerts Table:**
```sql
CREATE TABLE alerts (
    alert_id VARCHAR(50) PRIMARY KEY,
    incident_id VARCHAR(50),
    recipient_type ENUM('police', 'hospital', 'dashboard'),
    recipient_id VARCHAR(50),
    channel ENUM('api', 'sms', 'email', 'push'),
    status ENUM('pending', 'delivered', 'failed', 'acknowledged'),
    sent_at TIMESTAMP,
    delivered_at TIMESTAMP,
    acknowledged_at TIMESTAMP,
    FOREIGN KEY (incident_id) REFERENCES incidents(incident_id)
);
```

**Evidence Table:**
```sql
CREATE TABLE evidence (
    evidence_id VARCHAR(50) PRIMARY KEY,
    incident_id VARCHAR(50),
    type ENUM('image', 'video'),
    file_path VARCHAR(500),
    file_size_mb DECIMAL(10, 2),
    duration_sec INT,
    created_at TIMESTAMP,
    FOREIGN KEY (incident_id) REFERENCES incidents(incident_id)
);
```

### 3.2 Data Storage Strategy

**Video Storage:**
- Short-term: Redis/Memory buffer (5-10 seconds)
- Evidence clips: Object storage (S3/MinIO) - 30 days retention
- Archival: Cold storage after 30 days

**Database:**
- Primary: PostgreSQL for transactional data
- Time-series: InfluxDB for metrics and performance data
- Cache: Redis for real-time data and session management

**Data Retention:**
- Active incidents: 90 days in hot storage
- Archived incidents: 2 years in cold storage
- System logs: 30 days
- Performance metrics: 1 year

## 4. AI Model Design

### 4.1 Model Training Strategy

**Dataset Requirements:**
- Vehicle collision videos: 10,000+ labeled incidents
- Human posture in accidents: 5,000+ labeled scenarios
- False positive examples: 20,000+ non-accident scenarios
- Diverse conditions: day/night, weather, camera angles

**Training Pipeline:**
1. Data collection and annotation
2. Data augmentation (rotation, brightness, occlusion)
3. Model training with cross-validation
4. Hyperparameter tuning
5. Model evaluation on test set
6. Performance benchmarking

**Model Versioning:**
- Semantic versioning (v1.0.0, v1.1.0)
- A/B testing for new models
- Rollback capability
- Performance comparison tracking

### 4.2 Model Deployment

**Inference Optimization:**
- TensorRT for GPU optimization
- ONNX Runtime for cross-platform support
- Model quantization (FP16/INT8)
- Batch inference for efficiency

**Model Serving:**
- TensorFlow Serving or TorchServe
- Load balancing across GPU instances
- Auto-scaling based on load
- Health checks and monitoring

### 4.3 Continuous Improvement

**Feedback Loop:**
- Manual verification data for retraining
- False positive/negative analysis
- Performance metrics tracking
- Quarterly model updates

**Metrics Tracking:**
- Precision, Recall, F1-Score
- Inference latency
- False positive rate
- Detection accuracy by condition (day/night, weather)

## 5. Integration Design

### 5.1 CCTV Integration

**Supported Protocols:**
- RTSP (Real-Time Streaming Protocol)
- HTTP/HTTPS streaming
- ONVIF standard for camera discovery

**Connection Management:**
- Connection pooling
- Automatic reconnection with exponential backoff
- Stream health monitoring
- Failover to backup streams

### 5.2 Police System Integration

**Integration Methods:**
- REST API for incident data push
- Webhook for real-time notifications
- SMS gateway integration
- Email SMTP integration

**Data Exchange Format:**
- JSON for API communication
- Standardized incident schema
- Secure authentication (OAuth 2.0/API keys)

### 5.3 Hospital System Integration

**Integration Methods:**
- HL7 FHIR API for healthcare systems
- REST API for custom integrations
- SMS/Email for legacy systems

**Data Shared:**
- Incident severity and casualty estimates
- Location and ETA information
- Visual evidence (if permitted)
- Real-time status updates

### 5.4 Mapping Services Integration

**Purpose:**
- Geocoding (GPS to address conversion)
- Reverse geocoding
- Nearest hospital/police station lookup
- Route calculation for emergency vehicles

**Providers:**
- Google Maps API
- OpenStreetMap (Nominatim)
- Mapbox

## 6. Security Design

### 6.1 Authentication & Authorization

**User Authentication:**
- Multi-factor authentication (MFA)
- OAuth 2.0 / OpenID Connect
- Session management with JWT tokens
- Password policies (complexity, expiration)

**Role-Based Access Control (RBAC):**
- Admin: Full system access
- Operator: Monitor and verify incidents
- Police: View alerts and evidence
- Hospital: View medical-relevant alerts
- Viewer: Read-only dashboard access

### 6.2 Data Security

**Encryption:**
- TLS 1.3 for all network communication
- AES-256 for data at rest
- End-to-end encryption for sensitive data

**Video Feed Security:**
- Encrypted RTSP streams (RTSPS)
- VPN tunnels for camera connections
- Access control lists (ACLs)

**Evidence Integrity:**
- Digital signatures for evidence files
- Chain of custody logging
- Tamper detection mechanisms

### 6.3 Privacy & Compliance

**Data Privacy:**
- Anonymization of non-essential personal data
- Automatic blurring of faces (optional)
- Data retention policies
- GDPR/local regulation compliance

**Audit Logging:**
- All user actions logged
- System events tracked
- Evidence access logged
- Tamper-proof log storage

## 7. Deployment Architecture

### 7.1 Infrastructure Components

**Compute:**
- GPU nodes for AI inference (NVIDIA T4/A100)
- CPU nodes for services (8-16 cores)
- Load balancers (HAProxy/Nginx)

**Storage:**
- SSD for databases (PostgreSQL)
- Object storage for videos (S3/MinIO)
- NFS for shared file access

**Networking:**
- Private VPC for internal communication
- Public subnet for external APIs
- VPN for camera connections
- CDN for dashboard assets

### 7.2 Deployment Strategy

**Containerization:**
- Docker containers for all services
- Kubernetes for orchestration
- Helm charts for deployment
- Docker Compose for development

**Scaling Strategy:**
- Horizontal scaling for stateless services
- Vertical scaling for GPU workloads
- Auto-scaling based on CPU/GPU utilization
- Load balancing across instances

**High Availability:**
- Multi-zone deployment
- Database replication (master-slave)
- Redis cluster for caching
- Automatic failover mechanisms

### 7.3 Monitoring & Observability

**Metrics Collection:**
- Prometheus for metrics
- Grafana for visualization
- Custom dashboards for KPIs

**Key Metrics:**
- Detection latency (p50, p95, p99)
- Alert delivery time
- False positive rate
- System uptime
- GPU utilization
- Camera connection status

**Logging:**
- Centralized logging (ELK stack or Loki)
- Structured logging (JSON format)
- Log levels (DEBUG, INFO, WARN, ERROR)
- Log retention policies

**Alerting:**
- PagerDuty/Opsgenie for critical alerts
- Email/Slack for warnings
- Alert rules for system health
- Escalation policies

## 8. Performance Optimization

### 8.1 Video Processing Optimization

- Frame skipping during low-activity periods
- Region of interest (ROI) processing
- Multi-threaded frame processing
- GPU batch processing

### 8.2 Model Optimization

- Model pruning to reduce size
- Quantization (FP32 → FP16 → INT8)
- Knowledge distillation for smaller models
- TensorRT optimization

### 8.3 Network Optimization

- Message queue for asynchronous processing
- Connection pooling
- Data compression
- CDN for static assets

### 8.4 Database Optimization

- Indexing on frequently queried fields
- Query optimization
- Connection pooling
- Read replicas for reporting

## 9. Testing Strategy

### 9.1 Unit Testing

- Individual component testing
- Mock external dependencies
- Code coverage target: 80%+

### 9.2 Integration Testing

- Service-to-service communication
- Database integration
- External API integration
- End-to-end workflows

### 9.3 Performance Testing

- Load testing (50+ concurrent cameras)
- Stress testing (peak load scenarios)
- Latency testing (detection + alert < 15s)
- GPU utilization testing

### 9.4 AI Model Testing

- Accuracy testing on test dataset
- False positive rate measurement
- Edge case testing (night, rain, fog)
- A/B testing for model versions

### 9.5 User Acceptance Testing

- Dashboard usability testing
- Alert notification testing
- Mobile app testing
- Operator workflow testing

## 10. Disaster Recovery & Business Continuity

### 10.1 Backup Strategy

**Data Backups:**
- Database: Daily full backup, hourly incremental
- Evidence files: Replicated to secondary storage
- Configuration: Version controlled in Git
- Backup retention: 30 days

**Backup Testing:**
- Monthly restore drills
- Recovery time objective (RTO): 2 hours
- Recovery point objective (RPO): 1 hour

### 10.2 Failover Mechanisms

- Active-passive database replication
- Multi-region deployment (optional)
- Automatic service restart on failure
- Circuit breakers for external dependencies

### 10.3 Incident Response

- Incident response playbook
- On-call rotation schedule
- Escalation procedures
- Post-mortem analysis

## 11. Future Enhancements

### 11.1 Phase 2 Features

- Predictive analytics for accident-prone areas
- Integration with traffic signal systems
- Drone deployment for aerial view
- Weather data integration for risk assessment

### 11.2 Advanced AI Capabilities

- Fire and smoke detection
- License plate recognition
- Vehicle type classification
- Crowd detection and analysis

### 11.3 Extended Integrations

- Insurance company integration
- Traffic management system integration
- Social media alerts (Twitter/X)
- Public information system

## 12. Success Metrics

### 12.1 Technical Metrics

- Detection accuracy: ≥90%
- False positive rate: ≤5%
- Alert latency: ≤10 seconds
- System uptime: ≥99.5%
- Camera support: 50+ concurrent feeds

### 12.2 Business Metrics

- Emergency response time reduction: 40%
- Incident detection rate improvement
- User satisfaction score: ≥4.5/5
- System adoption rate: 80% of cameras

### 12.3 Operational Metrics

- Mean time to detect (MTTD): <5 seconds
- Mean time to alert (MTTA): <10 seconds
- Alert delivery success rate: ≥99%
- Manual verification rate: <10%

---

**Document Version:** 1.0  
**Last Updated:** February 8, 2026  
**Status:** Draft for Review
