# AgriSphere Emergency & Intelligence Network
## System Design Document

**Version:** 1.0  
**Date:** February 15, 2026  
**Status:** Production-Ready Architecture

---

## System Overview

AgriSphere is a cloud-native, microservices-based platform designed for high availability, scalability, and resilience. The architecture follows a distributed, event-driven design with offline-first mobile clients, intelligent edge processing, and centralized cloud orchestration.

**Key Architectural Principles:**

1. **Offline-First:** Mobile app functions without connectivity, syncs when online
2. **Event-Driven:** Asynchronous message processing for emergency broadcasts
3. **Microservices:** Loosely coupled services with independent scaling
4. **AI at Edge:** Disease detection models run on-device for instant results
5. **Multi-Channel:** WhatsApp, SMS, Push, and In-App notifications
6. **Geospatial-Native:** PostGIS for location-based queries and radius calculations
7. **API-First:** RESTful APIs with GraphQL for complex queries
8. **Cloud-Native:** Containerized services on Kubernetes with auto-scaling

**Technology Stack:**

- **Frontend:** React PWA (Progressive Web App), React Native (future native apps)
- **Backend:** Node.js (Express), Python (FastAPI for ML services)
- **Database:** PostgreSQL with PostGIS, Redis (cache), TimescaleDB (time-series)
- **Message Queue:** RabbitMQ / AWS SQS
- **Object Storage:** AWS S3 / MinIO
- **ML Framework:** TensorFlow Lite, PyTorch, ONNX
- **Communication:** Twilio (WhatsApp + SMS), Firebase Cloud Messaging
- **Infrastructure:** AWS (EKS, RDS, S3, Lambda, CloudFront)
- **Monitoring:** Prometheus, Grafana, ELK Stack
- **CI/CD:** GitHub Actions, ArgoCD

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                                 │
├─────────────────────────────────────────────────────────────────────┤
│  PWA (React)  │  Mobile App (React Native)  │  Authority Dashboard  │
│  Offline DB   │  TensorFlow Lite (Edge AI)  │  Admin Portal         │
└────────────┬────────────────────────────────────────────┬───────────┘
             │                                            │
             │  HTTPS/WSS                                 │
             │                                            │
┌────────────▼────────────────────────────────────────────▼───────────┐
│                      API GATEWAY LAYER                               │
├─────────────────────────────────────────────────────────────────────┤
│  AWS API Gateway / Kong                                             │
│  - Authentication (JWT)                                             │
│  - Rate Limiting                                                    │
│  - Request Routing                                                  │
│  - API Versioning                                                   │
└────────────┬────────────────────────────────────────────────────────┘
             │
             │  Internal Network
             │
┌────────────▼────────────────────────────────────────────────────────┐
│                    MICROSERVICES LAYER                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  Emergency   │  │  Crop Doctor │  │  Market      │             │
│  │  Service     │  │  Service     │  │  Intelligence│             │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘             │
│         │                  │                  │                     │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐             │
│  │  Geospatial  │  │  ML Inference│  │  Forecasting │             │
│  │  Service     │  │  Service     │  │  Service     │             │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘             │
│         │                  │                  │                     │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐             │
│  │  Notification│  │  User        │  │  Authority   │             │
│  │  Service     │  │  Service     │  │  Service     │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│                                                                      │
└────────────┬────────────────────────────────────────────────────────┘
             │
             │  Message Queue (RabbitMQ/SQS)
             │
┌────────────▼────────────────────────────────────────────────────────┐
│                      DATA LAYER                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  PostgreSQL  │  │  Redis       │  │  TimescaleDB │             │
│  │  (PostGIS)   │  │  (Cache)     │  │  (Metrics)   │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐                                │
│  │  S3          │  │  Elasticsearch│                                │
│  │  (Images)    │  │  (Search)    │                                │
│  └──────────────┘  └──────────────┘                                │
│                                                                      │
└────────────┬────────────────────────────────────────────────────────┘
             │
             │  External APIs
             │
┌────────────▼────────────────────────────────────────────────────────┐
│                    EXTERNAL INTEGRATIONS                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Twilio (WhatsApp/SMS)  │  Agmarknet API  │  IMD Weather API       │
│  Firebase (Push)        │  Google Maps    │  Payment Gateway       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Emergency Lifecycle Flow

### Phase 1: Emergency Raising

```
Farmer Mobile App
    │
    ├─ 1. User selects emergency type
    │     (Fire, Pest, Flood, Wildlife, Illegal Logging)
    │
    ├─ 2. Auto-capture GPS coordinates
    │     (Latitude, Longitude, Accuracy)
    │
    ├─ 3. Optional: Capture photos (max 3)
    │     (Compress to <2MB each)
    │
    ├─ 4. Select severity (Low/Medium/High/Critical)
    │
    ├─ 5. Add optional notes
    │
    └─ 6. Submit emergency
          │
          ├─ If ONLINE:
          │   └─> POST /api/v1/emergencies
          │
          └─ If OFFLINE:
              └─> Store in IndexedDB
                  └─> Sync when online (background job)
```

### Phase 2: Emergency Processing

```
API Gateway
    │
    └─> Emergency Service
          │
          ├─ 1. Validate request
          │     - Check authentication
          │     - Validate GPS coordinates
          │     - Validate emergency type
          │
          ├─ 2. Create emergency record
          │     - Generate unique emergency_id
          │     - Store in PostgreSQL
          │     - Set status = 'ACTIVE'
          │
          ├─ 3. Upload images to S3 (if present)
          │     - Generate presigned URLs
          │     - Async upload
          │
          ├─ 4. Trigger AI classification (if images present)
          │     └─> ML Inference Service
          │           └─> Emergency Classification Model
          │                 └─> Return: type, confidence
          │
          ├─ 5. Calculate affected radius
          │     - Fire: 2-5 km (based on wind speed)
          │     - Pest: 3-10 km (based on crop type)
          │     - Flood: 5-15 km (based on terrain)
          │     - Wildlife: 1-3 km
          │     - Illegal Logging: 5 km
          │
          ├─ 6. Query affected farmers
          │     └─> Geospatial Service
          │           └─> PostGIS query:
          │                 SELECT * FROM farmers
          │                 WHERE ST_DWithin(
          │                   location::geography,
          │                   ST_MakePoint(lng, lat)::geography,
          │                   radius_meters
          │                 )
          │
          ├─ 7. Query relevant authorities
          │     └─> Authority Service
          │           └─> Match by:
          │                 - Emergency type
          │                 - Jurisdiction (district/taluk)
          │                 - Department
          │
          ├─ 8. Publish to message queue
          │     └─> RabbitMQ: emergency.broadcast
          │           Payload: {
          │             emergency_id,
          │             recipients: [farmer_ids, authority_ids],
          │             channels: ['whatsapp', 'sms', 'push']
          │           }
          │
          └─ 9. Return response to client
                {
                  emergency_id,
                  status: 'ACTIVE',
                  affected_count: 150,
                  authorities_notified: 5
                }
```

### Phase 3: Notification Broadcasting

```
Notification Service (Consumer)
    │
    ├─ 1. Consume message from queue
    │     (emergency.broadcast)
    │
    ├─ 2. Fetch emergency details
    │     (from PostgreSQL)
    │
    ├─ 3. Fetch recipient preferences
    │     (WhatsApp opt-in, language, etc.)
    │
    ├─ 4. Generate localized messages
    │     (Hindi, Kannada, Tamil, etc.)
    │
    ├─ 5. Parallel broadcast to all channels
    │     │
    │     ├─> WhatsApp Business API (Twilio)
    │     │     - Template message with variables
    │     │     - Include image URLs
    │     │     - Include map link
    │     │     - Interactive buttons (Acknowledge, Respond)
    │     │
    │     ├─> SMS Gateway (Twilio/AWS SNS)
    │     │     - Text-only message
    │     │     - Include GPS coordinates
    │     │     - Include short URL to app
    │     │
    │     └─> Push Notifications (FCM)
    │           - Rich notification with image
    │           - Action buttons
    │           - Deep link to emergency details
    │
    ├─ 6. Track delivery status
    │     - Store in TimescaleDB
    │     - Update delivery metrics
    │
    └─ 7. Trigger spread risk prediction (async)
          └─> Forecasting Service
                └─> Spread Risk Model
                      Input: emergency_type, location, weather
                      Output: risk_score, predicted_radius, timeline
```

### Phase 4: Response Tracking

```
Recipient Actions
    │
    ├─ Acknowledge Alert
    │   └─> PATCH /api/v1/emergencies/{id}/acknowledge
    │         - Update recipient status
    │         - Increment acknowledgment count
    │
    ├─ Mark "Heading to Location"
    │   └─> PATCH /api/v1/emergencies/{id}/respond
    │         - Update recipient status
    │         - Track ETA (based on distance)
    │         - Notify emergency raiser
    │
    ├─ Add Response Notes/Photos
    │   └─> POST /api/v1/emergencies/{id}/updates
    │         - Store update in database
    │         - Broadcast to all recipients
    │
    └─ Mark "Emergency Resolved"
        └─> PATCH /api/v1/emergencies/{id}/resolve
              - Update status = 'RESOLVED'
              - Calculate response time
              - Send thank you notifications
              - Update farm reliability scores
```

---

## AI Crop Doctor Model Architecture

### Model Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                    IMAGE PREPROCESSING                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Input Image (JPEG/PNG)                                         │
│      │                                                           │
│      ├─ 1. Resize to 224x224 or 299x299                        │
│      ├─ 2. Normalize pixel values (0-1)                        │
│      ├─ 3. Data augmentation (rotation, flip, brightness)      │
│      └─ 4. Convert to tensor                                   │
│                                                                  │
└────────────┬────────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────────┐
│                  DISEASE DETECTION MODEL                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Architecture: EfficientNet-B3 (Transfer Learning)              │
│                                                                  │
│  ┌────────────────────────────────────────────────────┐        │
│  │  Pretrained Backbone (ImageNet)                    │        │
│  │  - Feature extraction layers (frozen)              │        │
│  └────────────┬───────────────────────────────────────┘        │
│               │                                                  │
│  ┌────────────▼───────────────────────────────────────┐        │
│  │  Custom Classification Head                        │        │
│  │  - Global Average Pooling                          │        │
│  │  - Dense(512, ReLU)                                │        │
│  │  - Dropout(0.3)                                    │        │
│  │  - Dense(256, ReLU)                                │        │
│  │  - Dropout(0.2)                                    │        │
│  │  - Dense(num_classes, Softmax)                     │        │
│  └────────────┬───────────────────────────────────────┘        │
│               │                                                  │
│               ▼                                                  │
│  Output: [class_probabilities]                                  │
│  Shape: (batch_size, num_classes)                               │
│                                                                  │
└────────────┬────────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────────┐
│                  POST-PROCESSING                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Apply confidence threshold (>0.7)                           │
│  2. Multi-label detection (top-3 predictions)                   │
│  3. Map class_id to disease metadata:                           │
│     - Disease name (localized)                                  │
│     - Crop type                                                 │
│     - Severity factors                                          │
│  4. Fetch treatment recommendations from knowledge base         │
│  5. Calculate severity score (1-10)                             │
│                                                                  │
└────────────┬────────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────────┐
│                  RESPONSE GENERATION                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  {                                                               │
│    "detections": [                                               │
│      {                                                           │
│        "disease_id": "tomato_late_blight",                      │
│        "disease_name": "Late Blight",                           │
│        "crop": "Tomato",                                        │
│        "confidence": 0.92,                                      │
│        "severity": 8,                                           │
│        "urgency": "IMMEDIATE",                                  │
│        "treatments": [...]                                      │
│      }                                                           │
│    ],                                                            │
│    "inference_time_ms": 1250                                    │
│  }                                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Training Strategy

**Dataset Composition:**
- PlantVillage: 50,000 images (38 classes)
- iNaturalist: 30,000 images (crop diseases)
- Synthetic augmentation: 100,000 images
- User-contributed (validated): 20,000 images
- Total: 200,000 images across 100+ disease classes

**Training Pipeline:**
1. **Data Preparation:**
   - Split: 70% train, 15% validation, 15% test
   - Stratified sampling (balanced classes)
   - Augmentation: rotation (±30°), flip, zoom (0.8-1.2x), brightness (±20%)

2. **Transfer Learning:**
   - Load EfficientNet-B3 pretrained on ImageNet
   - Freeze backbone layers
   - Train classification head (10 epochs)
   - Unfreeze top 50 layers
   - Fine-tune entire model (20 epochs)

3. **Hyperparameters:**
   - Optimizer: Adam (lr=0.001, decay=0.0001)
   - Loss: Categorical Crossentropy
   - Batch size: 32
   - Early stopping: patience=5

4. **Model Optimization:**
   - Quantization: INT8 (TensorFlow Lite)
   - Pruning: 30% weight pruning
   - Model size: 95MB → 28MB (post-optimization)

5. **Deployment:**
   - Convert to TensorFlow Lite (.tflite)
   - Bundle with mobile app
   - Fallback: Cloud inference API (if on-device fails)

### Severity Scoring Algorithm

```python
def calculate_severity(disease_id, crop_stage, weather, historical_data):
    """
    Severity Score: 1-10 scale
    Factors:
    - Disease aggressiveness (weight: 0.4)
    - Crop growth stage (weight: 0.2)
    - Weather conditions (weight: 0.2)
    - Historical spread rate (weight: 0.2)
    """
    
    # Disease aggressiveness (from knowledge base)
    disease_score = DISEASE_SEVERITY_MAP[disease_id]  # 1-10
    
    # Crop stage vulnerability
    stage_multiplier = {
        'seedling': 1.5,
        'vegetative': 1.2,
        'flowering': 1.3,
        'fruiting': 1.4,
        'maturity': 0.8
    }[crop_stage]
    
    # Weather favorability for disease
    weather_score = calculate_weather_favorability(
        disease_id, 
        weather['temperature'], 
        weather['humidity'], 
        weather['rainfall']
    )
    
    # Historical spread rate in region
    historical_score = get_historical_severity(
        disease_id, 
        location, 
        season
    )
    
    # Weighted average
    severity = (
        disease_score * 0.4 +
        (disease_score * stage_multiplier) * 0.2 +
        weather_score * 0.2 +
        historical_score * 0.2
    )
    
    # Normalize to 1-10
    severity = min(10, max(1, severity))
    
    # Urgency mapping
    urgency = {
        (1, 3): 'MONITOR',
        (4, 6): 'WITHIN_3_DAYS',
        (7, 8): 'WITHIN_24_HOURS',
        (9, 10): 'IMMEDIATE'
    }
    
    return {
        'severity': round(severity, 1),
        'urgency': get_urgency(severity, urgency)
    }
```

---

## Geospatial Broadcasting Logic

### Radius Calculation Algorithm

```python
def calculate_affected_radius(emergency_type, context):
    """
    Dynamic radius calculation based on emergency type and context
    """
    
    base_radius = {
        'FIRE': 2000,           # 2 km base
        'PEST_OUTBREAK': 5000,  # 5 km base
        'FLOOD': 10000,         # 10 km base
        'WILDLIFE': 1500,       # 1.5 km base
        'ILLEGAL_LOGGING': 5000 # 5 km base
    }
    
    radius = base_radius[emergency_type]
    
    # Fire: Adjust for wind speed and direction
    if emergency_type == 'FIRE':
        wind_speed = context.get('wind_speed', 0)  # km/h
        if wind_speed > 20:
            radius *= 2.5
        elif wind_speed > 10:
            radius *= 1.5
    
    # Pest: Adjust for crop density and type
    elif emergency_type == 'PEST_OUTBREAK':
        crop_density = get_crop_density(context['location'])
        if crop_density > 0.7:  # High density
            radius *= 2
        
        pest_mobility = PEST_MOBILITY_MAP.get(context.get('pest_type'), 1.0)
        radius *= pest_mobility
    
    # Flood: Adjust for terrain slope
    elif emergency_type == 'FLOOD':
        terrain_slope = get_terrain_slope(context['location'])
        if terrain_slope < 2:  # Flat terrain
            radius *= 1.5
    
    return min(radius, 15000)  # Cap at 15 km
```

### PostGIS Query Optimization

```sql
-- Create spatial index
CREATE INDEX idx_farmers_location ON farmers 
USING GIST (location);

-- Optimized radius query
SELECT 
    f.id,
    f.name,
    f.phone,
    f.language_preference,
    f.whatsapp_opt_in,
    ST_Distance(
        f.location::geography,
        ST_MakePoint(:emergency_lng, :emergency_lat)::geography
    ) AS distance_meters
FROM farmers f
WHERE 
    ST_DWithin(
        f.location::geography,
        ST_MakePoint(:emergency_lng, :emergency_lat)::geography,
        :radius_meters
    )
    AND f.is_active = true
    AND f.notification_enabled = true
ORDER BY distance_meters ASC
LIMIT 1000;  -- Safety limit

-- Directional query (for wind-driven emergencies like fire)
SELECT 
    f.id,
    f.name,
    ST_Distance(f.location::geography, :emergency_point::geography) AS distance,
    ST_Azimuth(:emergency_point, f.location) AS bearing_radians
FROM farmers f
WHERE 
    ST_DWithin(f.location::geography, :emergency_point::geography, :radius)
    AND ABS(
        DEGREES(ST_Azimuth(:emergency_point, f.location)) - :wind_direction
    ) < 45  -- Within 45° of wind direction
ORDER BY distance ASC;
```

---

## Spread Risk Modeling Logic

### Fire Spread Risk Model

```python
class FireSpreadRiskModel:
    """
    Predicts fire spread risk using weather, terrain, and vegetation data
    """
    
    def predict(self, emergency_location, weather, terrain, vegetation):
        # Feature engineering
        features = self._extract_features(
            emergency_location, weather, terrain, vegetation
        )
        
        # XGBoost model prediction
        risk_score = self.model.predict(features)[0]  # 0-100
        
        # Calculate predicted spread radius
        spread_radius = self._calculate_spread_radius(
            risk_score, weather['wind_speed']
        )
        
        # Estimate timeline
        timeline = self._estimate_timeline(
            spread_radius, weather, terrain
        )
        
        return {
            'risk_score': risk_score,
            'risk_level': self._get_risk_level(risk_score),
            'predicted_spread_radius_km': spread_radius,
            'timeline_hours': timeline,
            'recommendations': self._generate_recommendations(risk_score)
        }
    
    def _extract_features(self, location, weather, terrain, vegetation):
        return {
            'temperature': weather['temperature'],
            'humidity': weather['humidity'],
            'wind_speed': weather['wind_speed'],
            'wind_direction': weather['wind_direction'],
            'rainfall_24h': weather['rainfall_last_24h'],
            'terrain_slope': terrain['slope'],
            'terrain_aspect': terrain['aspect'],
            'vegetation_density': vegetation['ndvi'],  # From satellite
            'vegetation_type': vegetation['type'],
            'fuel_moisture': self._estimate_fuel_moisture(weather),
            'season': self._get_season(),
            'time_of_day': datetime.now().hour
        }
    
    def _calculate_spread_radius(self, risk_score, wind_speed):
        # Empirical formula
        base_radius = 0.5  # km
        risk_multiplier = risk_score / 20
        wind_multiplier = 1 + (wind_speed / 10)
        
        return base_radius * risk_multiplier * wind_multiplier
    
    def _estimate_timeline(self, spread_radius, weather, terrain):
        # Average spread rate: 0.5-2 km/hour depending on conditions
        spread_rate = 0.5  # km/h base
        
        if weather['wind_speed'] > 20:
            spread_rate *= 3
        elif weather['wind_speed'] > 10:
            spread_rate *= 2
        
        if terrain['slope'] > 15:
            spread_rate *= 1.5  # Uphill spread accelerates
        
        return spread_radius / spread_rate
```

### Pest Spread Risk Model

```python
class PestSpreadRiskModel:
    """
    Predicts pest outbreak spread using epidemiological SIR-like model
    """
    
    def predict(self, pest_type, location, weather, crop_density):
        # Get pest characteristics
        pest_params = PEST_DATABASE[pest_type]
        
        # Calculate reproduction rate (R0)
        r0 = self._calculate_r0(
            pest_params, weather, crop_density
        )
        
        # Simulate spread using modified SIR model
        spread_simulation = self._simulate_spread(
            r0, location, crop_density, days=14
        )
        
        return {
            'risk_score': self._calculate_risk_score(r0),
            'reproduction_rate': r0,
            'predicted_affected_area_km2': spread_simulation['area'],
            'predicted_farm_count': spread_simulation['farms'],
            'peak_day': spread_simulation['peak_day'],
            'containment_recommendations': self._get_containment_strategy(r0)
        }
    
    def _calculate_r0(self, pest_params, weather, crop_density):
        """
        Basic reproduction number (R0)
        R0 > 1: Outbreak will spread
        R0 < 1: Outbreak will die out
        """
        base_r0 = pest_params['base_reproduction_rate']
        
        # Temperature effect
        temp_optimal = pest_params['optimal_temperature']
        temp_effect = 1 - abs(weather['temperature'] - temp_optimal) / 20
        temp_effect = max(0.1, temp_effect)
        
        # Humidity effect
        humidity_effect = weather['humidity'] / 100
        
        # Crop density effect (more hosts = faster spread)
        density_effect = 1 + crop_density
        
        r0 = base_r0 * temp_effect * humidity_effect * density_effect
        
        return max(0, r0)
    
    def _simulate_spread(self, r0, location, crop_density, days):
        """
        Simplified SIR model for pest spread
        """
        # Initial conditions
        infected_area = 0.01  # km²
        susceptible_area = crop_density * 100  # km² within 10km radius
        
        results = []
        
        for day in range(days):
            # New infections
            new_infections = r0 * infected_area * (susceptible_area / 100)
            
            # Update compartments
            infected_area += new_infections
            susceptible_area -= new_infections
            
            results.append({
                'day': day,
                'infected_area': infected_area,
                'susceptible_area': susceptible_area
            })
            
            if susceptible_area <= 0:
                break
        
        peak_day = max(results, key=lambda x: x['infected_area'])
        
        return {
            'area': infected_area,
            'farms': int(infected_area / 0.02),  # Assume 2 hectares per farm
            'peak_day': peak_day['day']
        }
```

---


## Market Forecasting Model Design

### Price Forecasting Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    DATA COLLECTION LAYER                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Agmarknet   │  │  Weather     │  │  Festival    │         │
│  │  API         │  │  Data (IMD)  │  │  Calendar    │         │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘         │
│         │                  │                  │                 │
│         └──────────────────┴──────────────────┘                 │
│                            │                                     │
└────────────────────────────┼─────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                  FEATURE ENGINEERING                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Time-based features:                                           │
│  - Day of week, month, season                                   │
│  - Days to festival (Diwali, Holi, etc.)                       │
│  - Crop calendar phase                                          │
│                                                                  │
│  Price features:                                                │
│  - Lag features (t-1, t-7, t-30 days)                          │
│  - Rolling averages (7, 14, 30 days)                           │
│  - Price volatility                                             │
│  - Year-over-year change                                        │
│                                                                  │
│  Supply features:                                               │
│  - Arrival quantity                                             │
│  - Arrival trend                                                │
│  - Regional supply index                                        │
│                                                                  │
│  Weather features:                                              │
│  - Temperature, rainfall                                        │
│  - Growing degree days                                          │
│  - Drought index                                                │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ENSEMBLE MODEL                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Model 1: LSTM (Long Short-Term Memory)                         │
│  ├─ Captures temporal patterns                                  │
│  ├─ Input: 90-day price sequence                                │
│  └─ Output: 7-day and 30-day predictions                        │
│                                                                  │
│  Model 2: Prophet (Facebook)                                    │
│  ├─ Handles seasonality and holidays                            │
│  ├─ Robust to missing data                                      │
│  └─ Provides uncertainty intervals                              │
│                                                                  │
│  Model 3: XGBoost                                               │
│  ├─ Captures non-linear relationships                           │
│  ├─ Feature importance analysis                                 │
│  └─ Fast inference                                              │
│                                                                  │
│  Ensemble Strategy: Weighted Average                            │
│  ├─ LSTM: 40% weight                                            │
│  ├─ Prophet: 35% weight                                         │
│  └─ XGBoost: 25% weight                                         │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                  POST-PROCESSING                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  - Smooth predictions (remove noise)                            │
│  - Apply domain constraints (min/max prices)                    │
│  - Calculate confidence intervals (80%, 95%)                    │
│  - Generate trend indicators (↑ ↓ →)                           │
│  - Identify optimal selling windows                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### LSTM Model Implementation

```python
class PriceForecastingLSTM:
    def __init__(self, sequence_length=90, forecast_horizon=30):
        self.sequence_length = sequence_length
        self.forecast_horizon = forecast_horizon
        self.model = self._build_model()
    
    def _build_model(self):
        model = Sequential([
            LSTM(128, return_sequences=True, 
                 input_shape=(self.sequence_length, n_features)),
            Dropout(0.2),
            LSTM(64, return_sequences=True),
            Dropout(0.2),
            LSTM(32),
            Dropout(0.2),
            Dense(64, activation='relu'),
            Dense(self.forecast_horizon)
        ])
        
        model.compile(
            optimizer=Adam(learning_rate=0.001),
            loss='mse',
            metrics=['mae', 'mape']
        )
        
        return model
    
    def train(self, X_train, y_train, X_val, y_val):
        early_stopping = EarlyStopping(
            monitor='val_loss', patience=10, restore_best_weights=True
        )
        
        reduce_lr = ReduceLROnPlateau(
            monitor='val_loss', factor=0.5, patience=5
        )
        
        history = self.model.fit(
            X_train, y_train,
            validation_data=(X_val, y_val),
            epochs=100,
            batch_size=32,
            callbacks=[early_stopping, reduce_lr],
            verbose=1
        )
        
        return history
    
    def predict(self, X):
        predictions = self.model.predict(X)
        return predictions
```

---

## Profit Optimization Engine Logic

### Decision Engine Algorithm

```python
class SellNowVsStoreDecisionEngine:
    """
    Determines optimal selling strategy based on:
    - Current price vs forecasted price
    - Storage costs
    - Perishability
    - Risk tolerance
    """
    
    def analyze(self, commodity, quantity, current_price, 
                storage_cost_per_day, max_storage_days):
        
        # Get price forecast
        forecast = self.get_price_forecast(commodity, days=30)
        
        # Calculate expected profit for each strategy
        strategies = []
        
        # Strategy 1: Sell now
        sell_now_profit = quantity * current_price
        strategies.append({
            'strategy': 'SELL_NOW',
            'expected_profit': sell_now_profit,
            'risk': 'LOW',
            'days_to_wait': 0
        })
        
        # Strategy 2-N: Store and sell later
        for days in range(7, min(max_storage_days, 30), 7):
            forecasted_price = forecast[days]['price']
            confidence = forecast[days]['confidence']
            
            # Calculate storage cost
            total_storage_cost = storage_cost_per_day * days * quantity
            
            # Calculate expected profit
            gross_revenue = quantity * forecasted_price
            net_profit = gross_revenue - total_storage_cost
            
            # Adjust for perishability
            perishability_loss = self._calculate_perishability_loss(
                commodity, days
            )
            net_profit *= (1 - perishability_loss)
            
            # Risk assessment
            risk_level = self._assess_risk(
                current_price, forecasted_price, confidence, days
            )
            
            strategies.append({
                'strategy': f'STORE_{days}_DAYS',
                'expected_profit': net_profit,
                'risk': risk_level,
                'days_to_wait': days,
                'forecasted_price': forecasted_price,
                'storage_cost': total_storage_cost,
                'confidence': confidence
            })
        
        # Find optimal strategy
        optimal = max(strategies, key=lambda x: x['expected_profit'])
        
        # Calculate profit difference
        profit_gain = optimal['expected_profit'] - sell_now_profit
        profit_gain_pct = (profit_gain / sell_now_profit) * 100
        
        # Generate recommendation
        recommendation = self._generate_recommendation(
            optimal, profit_gain_pct, strategies
        )
        
        return {
            'recommendation': recommendation,
            'optimal_strategy': optimal,
            'all_strategies': strategies,
            'profit_gain': profit_gain,
            'profit_gain_percentage': profit_gain_pct
        }
    
    def _calculate_perishability_loss(self, commodity, days):
        """
        Estimate quality degradation over time
        """
        perishability_rates = {
            'tomato': 0.03,      # 3% per day
            'potato': 0.005,     # 0.5% per day
            'onion': 0.002,      # 0.2% per day
            'wheat': 0.0001,     # 0.01% per day
            'rice': 0.0001,
            'chili': 0.01
        }
        
        rate = perishability_rates.get(commodity.lower(), 0.01)
        loss = 1 - math.exp(-rate * days)
        
        return min(loss, 0.5)  # Cap at 50% loss
    
    def _assess_risk(self, current_price, forecasted_price, 
                     confidence, days):
        """
        Risk assessment based on price volatility and forecast confidence
        """
        price_change_pct = ((forecasted_price - current_price) / 
                           current_price) * 100
        
        if confidence < 0.6:
            return 'HIGH'
        elif price_change_pct < 5 and days > 14:
            return 'MEDIUM'
        elif price_change_pct < 0:
            return 'HIGH'
        else:
            return 'LOW'
    
    def _generate_recommendation(self, optimal, profit_gain_pct, strategies):
        """
        Generate human-readable recommendation
        """
        if optimal['strategy'] == 'SELL_NOW':
            return {
                'action': 'SELL_NOW',
                'reason': 'Current price is optimal. Forecasted prices are lower or storage costs outweigh potential gains.',
                'confidence': 'HIGH'
            }
        elif profit_gain_pct > 20:
            return {
                'action': 'STORE',
                'days': optimal['days_to_wait'],
                'reason': f'Prices expected to rise by {profit_gain_pct:.1f}%. Potential profit gain: ₹{optimal["expected_profit"] - strategies[0]["expected_profit"]:.0f}',
                'confidence': 'HIGH' if optimal['confidence'] > 0.8 else 'MEDIUM'
            }
        elif profit_gain_pct > 10:
            return {
                'action': 'STORE',
                'days': optimal['days_to_wait'],
                'reason': f'Moderate price increase expected ({profit_gain_pct:.1f}%). Consider storage if facilities available.',
                'confidence': 'MEDIUM'
            }
        else:
            return {
                'action': 'SELL_NOW',
                'reason': 'Marginal price increase does not justify storage costs and risks.',
                'confidence': 'MEDIUM'
            }
```

---

## Microservices Breakdown

### Service Architecture

**1. Emergency Service**
- **Responsibility:** Emergency lifecycle management
- **Tech Stack:** Node.js (Express), PostgreSQL, PostGIS
- **Endpoints:**
  - POST /api/v1/emergencies
  - GET /api/v1/emergencies/{id}
  - PATCH /api/v1/emergencies/{id}/acknowledge
  - PATCH /api/v1/emergencies/{id}/respond
  - PATCH /api/v1/emergencies/{id}/resolve
  - GET /api/v1/emergencies/heatmap
- **Dependencies:** Geospatial Service, ML Inference Service, Notification Service

**2. Crop Doctor Service**
- **Responsibility:** Disease detection and treatment recommendations
- **Tech Stack:** Python (FastAPI), PostgreSQL, S3
- **Endpoints:**
  - POST /api/v1/diagnoses
  - GET /api/v1/diagnoses/{id}
  - GET /api/v1/diagnoses/history
  - GET /api/v1/treatments/{disease_id}
- **Dependencies:** ML Inference Service

**3. Market Intelligence Service**
- **Responsibility:** Price data aggregation and forecasting
- **Tech Stack:** Python (FastAPI), TimescaleDB, Redis
- **Endpoints:**
  - GET /api/v1/prices/current
  - GET /api/v1/prices/forecast
  - POST /api/v1/decisions/sell-or-store
  - GET /api/v1/mandis
- **Dependencies:** Forecasting Service, External APIs (Agmarknet)

**4. Geospatial Service**
- **Responsibility:** Location-based queries and farm mapping
- **Tech Stack:** Node.js (Express), PostGIS
- **Endpoints:**
  - POST /api/v1/farms/plots
  - GET /api/v1/farms/{farmer_id}/plots
  - POST /api/v1/geo/radius-query
  - POST /api/v1/geo/calculate-area
- **Dependencies:** None

**5. ML Inference Service**
- **Responsibility:** AI model serving
- **Tech Stack:** Python (FastAPI), TensorFlow Serving, PyTorch
- **Endpoints:**
  - POST /api/v1/ml/classify-emergency
  - POST /api/v1/ml/detect-disease
  - POST /api/v1/ml/predict-spread-risk
- **Dependencies:** Model storage (S3)

**6. Forecasting Service**
- **Responsibility:** Price and spread risk predictions
- **Tech Stack:** Python (FastAPI), TimescaleDB
- **Endpoints:**
  - POST /api/v1/forecast/price
  - POST /api/v1/forecast/spread-risk
- **Dependencies:** ML Inference Service, Weather API

**7. Notification Service**
- **Responsibility:** Multi-channel message delivery
- **Tech Stack:** Node.js (Express), RabbitMQ, Redis
- **Endpoints:**
  - POST /api/v1/notifications/send
  - GET /api/v1/notifications/{id}/status
- **Dependencies:** Twilio, Firebase, AWS SNS

**8. User Service**
- **Responsibility:** User authentication and profile management
- **Tech Stack:** Node.js (Express), PostgreSQL, Redis
- **Endpoints:**
  - POST /api/v1/auth/register
  - POST /api/v1/auth/login
  - POST /api/v1/auth/verify-otp
  - GET /api/v1/users/profile
  - PATCH /api/v1/users/profile
- **Dependencies:** SMS Gateway (OTP)

**9. Authority Service**
- **Responsibility:** Authority directory and routing
- **Tech Stack:** Node.js (Express), PostgreSQL
- **Endpoints:**
  - GET /api/v1/authorities
  - POST /api/v1/authorities/route-emergency
  - GET /api/v1/authorities/dashboard
- **Dependencies:** None

---

## API Endpoint Structure

### RESTful API Design Principles

- **Versioning:** /api/v1/
- **Resource-based URLs:** /emergencies, /diagnoses, /prices
- **HTTP Methods:** GET (read), POST (create), PATCH (update), DELETE (delete)
- **Status Codes:** 200 (OK), 201 (Created), 400 (Bad Request), 401 (Unauthorized), 404 (Not Found), 500 (Server Error)
- **Pagination:** ?page=1&limit=20
- **Filtering:** ?type=FIRE&status=ACTIVE
- **Sorting:** ?sort=created_at&order=desc
- **Response Format:** JSON

### Core API Endpoints

```yaml
# Emergency Management
POST   /api/v1/emergencies
GET    /api/v1/emergencies
GET    /api/v1/emergencies/{id}
PATCH  /api/v1/emergencies/{id}/acknowledge
PATCH  /api/v1/emergencies/{id}/respond
PATCH  /api/v1/emergencies/{id}/resolve
POST   /api/v1/emergencies/{id}/updates
GET    /api/v1/emergencies/heatmap
GET    /api/v1/emergencies/stats

# Crop Doctor
POST   /api/v1/diagnoses
GET    /api/v1/diagnoses/{id}
GET    /api/v1/diagnoses/history
GET    /api/v1/diseases
GET    /api/v1/diseases/{id}
GET    /api/v1/treatments/{disease_id}

# Market Intelligence
GET    /api/v1/prices/current
GET    /api/v1/prices/forecast
GET    /api/v1/prices/history
POST   /api/v1/decisions/sell-or-store
GET    /api/v1/mandis
GET    /api/v1/mandis/{id}/prices

# Farm Management
POST   /api/v1/farms/plots
GET    /api/v1/farms/{farmer_id}/plots
PATCH  /api/v1/farms/plots/{id}
DELETE /api/v1/farms/plots/{id}
GET    /api/v1/farms/{farmer_id}/profile

# Climate & Irrigation
GET    /api/v1/weather/current
GET    /api/v1/weather/forecast
POST   /api/v1/irrigation/calculate
GET    /api/v1/crop-planning/recommendations

# User Management
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/verify-otp
POST   /api/v1/auth/refresh-token
GET    /api/v1/users/profile
PATCH  /api/v1/users/profile
PATCH  /api/v1/users/preferences

# Authority Management
GET    /api/v1/authorities
GET    /api/v1/authorities/dashboard
PATCH  /api/v1/authorities/emergencies/{id}/assign
GET    /api/v1/authorities/analytics

# Community
POST   /api/v1/issues
GET    /api/v1/issues
PATCH  /api/v1/issues/{id}/vote
GET    /api/v1/reliability-score
```

### Sample API Request/Response

**POST /api/v1/emergencies**

Request:
```json
{
  "type": "FIRE",
  "severity": "HIGH",
  "location": {
    "latitude": 12.9716,
    "longitude": 77.5946,
    "accuracy": 10
  },
  "description": "Farm fire spreading rapidly",
  "images": ["image1_base64", "image2_base64"],
  "farmer_id": "farmer_12345"
}
```

Response:
```json
{
  "success": true,
  "data": {
    "emergency_id": "emg_abc123xyz",
    "status": "ACTIVE",
    "type": "FIRE",
    "severity": "HIGH",
    "location": {
      "latitude": 12.9716,
      "longitude": 77.5946
    },
    "created_at": "2026-02-15T10:30:00Z",
    "affected_radius_km": 3.5,
    "farmers_notified": 87,
    "authorities_notified": 3,
    "estimated_response_time_minutes": 15,
    "spread_risk": {
      "score": 75,
      "level": "HIGH",
      "predicted_radius_km": 5.2,
      "timeline_hours": 2
    }
  }
}
```

---


## Database Schema Overview

### Core Tables

**1. users**
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone VARCHAR(15) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    role VARCHAR(20) NOT NULL, -- 'FARMER', 'AUTHORITY', 'ADMIN'
    language_preference VARCHAR(10) DEFAULT 'en',
    whatsapp_opt_in BOOLEAN DEFAULT false,
    notification_enabled BOOLEAN DEFAULT true,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_role ON users(role);
```

**2. farmers**
```sql
CREATE TABLE farmers (
    id UUID PRIMARY KEY REFERENCES users(id),
    village VARCHAR(100),
    district VARCHAR(100),
    state VARCHAR(50),
    location GEOGRAPHY(POINT, 4326), -- PostGIS
    primary_crop VARCHAR(50),
    total_land_area_hectares DECIMAL(10, 2),
    reliability_score INTEGER DEFAULT 50,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_farmers_location ON farmers USING GIST(location);
CREATE INDEX idx_farmers_district ON farmers(district);
```

**3. farm_plots**
```sql
CREATE TABLE farm_plots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farmer_id UUID REFERENCES farmers(id),
    plot_name VARCHAR(100),
    boundary GEOGRAPHY(POLYGON, 4326), -- PostGIS
    area_hectares DECIMAL(10, 4),
    crop VARCHAR(50),
    sowing_date DATE,
    expected_harvest_date DATE,
    irrigation_source VARCHAR(50),
    soil_type VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_farm_plots_farmer ON farm_plots(farmer_id);
CREATE INDEX idx_farm_plots_boundary ON farm_plots USING GIST(boundary);
```

**4. emergencies**
```sql
CREATE TABLE emergencies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    emergency_id VARCHAR(50) UNIQUE NOT NULL,
    farmer_id UUID REFERENCES farmers(id),
    type VARCHAR(50) NOT NULL, -- 'FIRE', 'PEST_OUTBREAK', etc.
    severity VARCHAR(20) NOT NULL, -- 'LOW', 'MEDIUM', 'HIGH', 'CRITICAL'
    status VARCHAR(20) DEFAULT 'ACTIVE', -- 'ACTIVE', 'IN_PROGRESS', 'RESOLVED'
    location GEOGRAPHY(POINT, 4326),
    description TEXT,
    affected_radius_meters INTEGER,
    ai_classification JSONB, -- {type, confidence, metadata}
    spread_risk JSONB, -- {score, predicted_radius, timeline}
    created_at TIMESTAMP DEFAULT NOW(),
    resolved_at TIMESTAMP,
    response_time_minutes INTEGER
);

CREATE INDEX idx_emergencies_farmer ON emergencies(farmer_id);
CREATE INDEX idx_emergencies_location ON emergencies USING GIST(location);
CREATE INDEX idx_emergencies_type ON emergencies(type);
CREATE INDEX idx_emergencies_status ON emergencies(status);
CREATE INDEX idx_emergencies_created_at ON emergencies(created_at DESC);
```

**5. emergency_images**
```sql
CREATE TABLE emergency_images (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    emergency_id UUID REFERENCES emergencies(id),
    image_url VARCHAR(500) NOT NULL,
    thumbnail_url VARCHAR(500),
    uploaded_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_emergency_images_emergency ON emergency_images(emergency_id);
```

**6. emergency_notifications**
```sql
CREATE TABLE emergency_notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    emergency_id UUID REFERENCES emergencies(id),
    recipient_id UUID REFERENCES users(id),
    recipient_type VARCHAR(20), -- 'FARMER', 'AUTHORITY'
    channel VARCHAR(20), -- 'WHATSAPP', 'SMS', 'PUSH'
    status VARCHAR(20), -- 'SENT', 'DELIVERED', 'READ', 'FAILED'
    distance_meters INTEGER,
    sent_at TIMESTAMP DEFAULT NOW(),
    delivered_at TIMESTAMP,
    read_at TIMESTAMP
);

CREATE INDEX idx_emergency_notifications_emergency ON emergency_notifications(emergency_id);
CREATE INDEX idx_emergency_notifications_recipient ON emergency_notifications(recipient_id);
```

**7. emergency_responses**
```sql
CREATE TABLE emergency_responses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    emergency_id UUID REFERENCES emergencies(id),
    responder_id UUID REFERENCES users(id),
    action VARCHAR(50), -- 'ACKNOWLEDGED', 'HEADING_TO_LOCATION', 'ON_SITE'
    notes TEXT,
    location GEOGRAPHY(POINT, 4326),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_emergency_responses_emergency ON emergency_responses(emergency_id);
```

**8. diagnoses**
```sql
CREATE TABLE diagnoses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    diagnosis_id VARCHAR(50) UNIQUE NOT NULL,
    farmer_id UUID REFERENCES farmers(id),
    plot_id UUID REFERENCES farm_plots(id),
    image_url VARCHAR(500) NOT NULL,
    crop VARCHAR(50),
    detections JSONB NOT NULL, -- [{disease_id, confidence, severity}]
    severity_score INTEGER,
    urgency VARCHAR(20),
    treatments JSONB, -- [{treatment_id, steps, products}]
    farmer_feedback JSONB, -- {effectiveness, notes}
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_diagnoses_farmer ON diagnoses(farmer_id);
CREATE INDEX idx_diagnoses_plot ON diagnoses(plot_id);
CREATE INDEX idx_diagnoses_created_at ON diagnoses(created_at DESC);
```

**9. diseases**
```sql
CREATE TABLE diseases (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    disease_id VARCHAR(100) UNIQUE NOT NULL,
    name JSONB NOT NULL, -- {en: "Late Blight", hi: "लेट ब्लाइट"}
    crop VARCHAR(50),
    description JSONB,
    symptoms JSONB,
    causes JSONB,
    severity_factors JSONB,
    spread_rate VARCHAR(20), -- 'SLOW', 'MODERATE', 'FAST'
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_diseases_crop ON diseases(crop);
```

**10. treatments**
```sql
CREATE TABLE treatments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    treatment_id VARCHAR(100) UNIQUE NOT NULL,
    disease_id VARCHAR(100) REFERENCES diseases(disease_id),
    type VARCHAR(20), -- 'ORGANIC', 'CHEMICAL', 'CULTURAL'
    steps JSONB NOT NULL, -- [{step_number, description, duration}]
    products JSONB, -- [{name, dosage, application_method}]
    effectiveness_score INTEGER,
    cost_estimate JSONB, -- {min, max, currency}
    safety_precautions JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_treatments_disease ON treatments(disease_id);
```

**11. mandi_prices**
```sql
CREATE TABLE mandi_prices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    mandi_name VARCHAR(100) NOT NULL,
    mandi_code VARCHAR(50),
    state VARCHAR(50),
    district VARCHAR(100),
    commodity VARCHAR(100) NOT NULL,
    variety VARCHAR(100),
    price_per_quintal DECIMAL(10, 2),
    arrival_quantity_tonnes DECIMAL(10, 2),
    price_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_mandi_prices_commodity ON mandi_prices(commodity);
CREATE INDEX idx_mandi_prices_date ON mandi_prices(price_date DESC);
CREATE INDEX idx_mandi_prices_mandi ON mandi_prices(mandi_name);
CREATE UNIQUE INDEX idx_mandi_prices_unique ON mandi_prices(
    mandi_code, commodity, variety, price_date
);
```

**12. price_forecasts**
```sql
CREATE TABLE price_forecasts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    commodity VARCHAR(100) NOT NULL,
    mandi_code VARCHAR(50),
    forecast_date DATE NOT NULL,
    predicted_price DECIMAL(10, 2),
    confidence_lower DECIMAL(10, 2),
    confidence_upper DECIMAL(10, 2),
    confidence_level DECIMAL(5, 2), -- 0.80 for 80%
    model_version VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_price_forecasts_commodity ON price_forecasts(commodity);
CREATE INDEX idx_price_forecasts_date ON price_forecasts(forecast_date);
```

**13. authorities**
```sql
CREATE TABLE authorities (
    id UUID PRIMARY KEY REFERENCES users(id),
    department VARCHAR(100) NOT NULL, -- 'AGRICULTURE', 'FIRE', 'FOREST', etc.
    designation VARCHAR(100),
    jurisdiction_type VARCHAR(50), -- 'DISTRICT', 'TALUK', 'STATE'
    jurisdiction_value VARCHAR(100), -- District/Taluk name
    emergency_types VARCHAR(200)[], -- Array of emergency types they handle
    contact_email VARCHAR(100),
    office_location GEOGRAPHY(POINT, 4326),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_authorities_department ON authorities(department);
CREATE INDEX idx_authorities_jurisdiction ON authorities(jurisdiction_type, jurisdiction_value);
```

**14. community_issues**
```sql
CREATE TABLE community_issues (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id VARCHAR(50) UNIQUE NOT NULL,
    farmer_id UUID REFERENCES farmers(id),
    type VARCHAR(50), -- 'ROAD', 'ELECTRICITY', 'WATER', 'OTHER'
    description TEXT,
    location GEOGRAPHY(POINT, 4326),
    images JSONB,
    status VARCHAR(20) DEFAULT 'OPEN', -- 'OPEN', 'IN_PROGRESS', 'RESOLVED'
    votes INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    resolved_at TIMESTAMP
);

CREATE INDEX idx_community_issues_farmer ON community_issues(farmer_id);
CREATE INDEX idx_community_issues_status ON community_issues(status);
```

---

## Authority Directory Mapping System

### Authority Routing Logic

```python
class AuthorityRouter:
    """
    Routes emergencies to relevant authorities based on:
    - Emergency type
    - Geographic jurisdiction
    - Department responsibility
    """
    
    # Emergency type to department mapping
    EMERGENCY_DEPARTMENT_MAP = {
        'FIRE': ['FIRE_DEPARTMENT', 'DISASTER_MANAGEMENT'],
        'PEST_OUTBREAK': ['AGRICULTURE', 'HORTICULTURE'],
        'FLOOD': ['DISASTER_MANAGEMENT', 'IRRIGATION'],
        'WILDLIFE': ['FOREST_DEPARTMENT', 'WILDLIFE'],
        'ILLEGAL_LOGGING': ['FOREST_DEPARTMENT', 'POLICE'],
        'MEDICAL': ['HEALTH_DEPARTMENT', 'AMBULANCE']
    }
    
    def route_emergency(self, emergency):
        """
        Find all relevant authorities for an emergency
        """
        # Get relevant departments
        departments = self.EMERGENCY_DEPARTMENT_MAP.get(
            emergency['type'], ['AGRICULTURE']
        )
        
        # Get jurisdiction (district/taluk)
        jurisdiction = self._get_jurisdiction(emergency['location'])
        
        # Query authorities
        authorities = self._query_authorities(
            departments=departments,
            district=jurisdiction['district'],
            taluk=jurisdiction['taluk']
        )
        
        # Prioritize by jurisdiction level
        authorities = self._prioritize_authorities(
            authorities, jurisdiction
        )
        
        return authorities
    
    def _get_jurisdiction(self, location):
        """
        Reverse geocode to get district and taluk
        """
        # Use PostGIS or external geocoding API
        result = reverse_geocode(location['latitude'], location['longitude'])
        
        return {
            'district': result['district'],
            'taluk': result['taluk'],
            'state': result['state']
        }
    
    def _query_authorities(self, departments, district, taluk):
        """
        Query database for matching authorities
        """
        query = """
            SELECT 
                a.id,
                u.name,
                u.phone,
                a.department,
                a.designation,
                a.jurisdiction_type,
                a.jurisdiction_value,
                ST_Distance(
                    a.office_location::geography,
                    ST_MakePoint(:lng, :lat)::geography
                ) AS distance_meters
            FROM authorities a
            JOIN users u ON a.id = u.id
            WHERE 
                a.department = ANY(:departments)
                AND (
                    (a.jurisdiction_type = 'DISTRICT' AND a.jurisdiction_value = :district)
                    OR (a.jurisdiction_type = 'TALUK' AND a.jurisdiction_value = :taluk)
                    OR (a.jurisdiction_type = 'STATE')
                )
                AND u.is_active = true
            ORDER BY 
                CASE a.jurisdiction_type
                    WHEN 'TALUK' THEN 1
                    WHEN 'DISTRICT' THEN 2
                    WHEN 'STATE' THEN 3
                END,
                distance_meters ASC
        """
        
        return execute_query(query, {
            'departments': departments,
            'district': district,
            'taluk': taluk,
            'lat': location['latitude'],
            'lng': location['longitude']
        })
    
    def _prioritize_authorities(self, authorities, jurisdiction):
        """
        Prioritize authorities by relevance
        """
        # Taluk-level authorities first
        # Then district-level
        # Then state-level
        # Within each level, sort by distance
        
        return sorted(authorities, key=lambda x: (
            {'TALUK': 1, 'DISTRICT': 2, 'STATE': 3}[x['jurisdiction_type']],
            x['distance_meters']
        ))
```

### Authority Dashboard Features

```python
class AuthorityDashboard:
    """
    Provides analytics and management interface for authorities
    """
    
    def get_dashboard_data(self, authority_id, date_range):
        """
        Aggregate emergency data for authority dashboard
        """
        return {
            'summary': self._get_summary_stats(authority_id, date_range),
            'active_emergencies': self._get_active_emergencies(authority_id),
            'heatmap_data': self._get_heatmap_data(authority_id, date_range),
            'response_metrics': self._get_response_metrics(authority_id, date_range),
            'trends': self._get_trends(authority_id, date_range)
        }
    
    def _get_summary_stats(self, authority_id, date_range):
        """
        Total emergencies, avg response time, resolution rate
        """
        query = """
            SELECT 
                COUNT(*) as total_emergencies,
                COUNT(CASE WHEN status = 'RESOLVED' THEN 1 END) as resolved,
                AVG(response_time_minutes) as avg_response_time,
                COUNT(CASE WHEN status = 'ACTIVE' THEN 1 END) as active
            FROM emergencies e
            JOIN emergency_notifications en ON e.id = en.emergency_id
            WHERE 
                en.recipient_id = :authority_id
                AND e.created_at BETWEEN :start_date AND :end_date
        """
        
        return execute_query(query, {
            'authority_id': authority_id,
            'start_date': date_range['start'],
            'end_date': date_range['end']
        })
    
    def _get_active_emergencies(self, authority_id):
        """
        List of currently active emergencies
        """
        query = """
            SELECT 
                e.emergency_id,
                e.type,
                e.severity,
                e.location,
                e.created_at,
                f.name as farmer_name,
                f.phone as farmer_phone,
                ST_Distance(
                    e.location::geography,
                    a.office_location::geography
                ) / 1000 as distance_km
            FROM emergencies e
            JOIN farmers f ON e.farmer_id = f.id
            JOIN authorities a ON a.id = :authority_id
            JOIN emergency_notifications en ON e.id = en.emergency_id
            WHERE 
                en.recipient_id = :authority_id
                AND e.status IN ('ACTIVE', 'IN_PROGRESS')
            ORDER BY e.severity DESC, e.created_at ASC
        """
        
        return execute_query(query, {'authority_id': authority_id})
```

---

## Offline Sync Architecture

### Client-Side Offline Storage

```javascript
// IndexedDB Schema
const DB_NAME = 'agrisphere_offline';
const DB_VERSION = 1;

const STORES = {
  emergencies: {
    keyPath: 'id',
    indexes: ['status', 'created_at', 'sync_status']
  },
  diagnoses: {
    keyPath: 'id',
    indexes: ['created_at', 'sync_status']
  },
  farm_plots: {
    keyPath: 'id',
    indexes: ['farmer_id']
  },
  prices: {
    keyPath: 'id',
    indexes: ['commodity', 'date']
  },
  sync_queue: {
    keyPath: 'id',
    indexes: ['priority', 'created_at']
  }
};

// Initialize IndexedDB
function initDB() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(DB_NAME, DB_VERSION);
    
    request.onerror = () => reject(request.error);
    request.onsuccess = () => resolve(request.result);
    
    request.onupgradeneeded = (event) => {
      const db = event.target.result;
      
      Object.entries(STORES).forEach(([storeName, config]) => {
        if (!db.objectStoreNames.contains(storeName)) {
          const store = db.createObjectStore(storeName, {
            keyPath: config.keyPath,
            autoIncrement: true
          });
          
          config.indexes.forEach(index => {
            store.createIndex(index, index, { unique: false });
          });
        }
      });
    };
  });
}
```

### Sync Strategy

```javascript
class OfflineSyncManager {
  constructor() {
    this.syncInProgress = false;
    this.syncQueue = [];
  }
  
  /**
   * Add operation to sync queue
   */
  async queueOperation(operation) {
    const db = await initDB();
    const tx = db.transaction(['sync_queue'], 'readwrite');
    const store = tx.objectStore('sync_queue');
    
    const queueItem = {
      id: generateUUID(),
      operation: operation.type, // 'CREATE', 'UPDATE', 'DELETE'
      resource: operation.resource, // 'emergency', 'diagnosis', etc.
      data: operation.data,
      priority: operation.priority || 5, // 1 (highest) to 10 (lowest)
      created_at: new Date().toISOString(),
      retry_count: 0,
      max_retries: 3
    };
    
    await store.add(queueItem);
    
    // Trigger sync if online
    if (navigator.onLine) {
      this.startSync();
    }
  }
  
  /**
   * Process sync queue when online
   */
  async startSync() {
    if (this.syncInProgress) return;
    
    this.syncInProgress = true;
    
    try {
      const db = await initDB();
      const tx = db.transaction(['sync_queue'], 'readonly');
      const store = tx.objectStore('sync_queue');
      const index = store.index('priority');
      
      // Get all pending operations, sorted by priority
      const operations = await index.getAll();
      
      for (const op of operations) {
        try {
          await this.syncOperation(op);
          await this.removeFromQueue(op.id);
        } catch (error) {
          console.error('Sync failed for operation:', op.id, error);
          await this.handleSyncFailure(op);
        }
      }
    } finally {
      this.syncInProgress = false;
    }
  }
  
  /**
   * Sync individual operation
   */
  async syncOperation(operation) {
    const endpoint = this.getEndpoint(operation.resource, operation.operation);
    const method = this.getHTTPMethod(operation.operation);
    
    const response = await fetch(endpoint, {
      method: method,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${await getAuthToken()}`
      },
      body: JSON.stringify(operation.data)
    });
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    const result = await response.json();
    
    // Update local storage with server response
    await this.updateLocalStorage(operation.resource, result.data);
    
    return result;
  }
  
  /**
   * Handle sync failure
   */
  async handleSyncFailure(operation) {
    const db = await initDB();
    const tx = db.transaction(['sync_queue'], 'readwrite');
    const store = tx.objectStore('sync_queue');
    
    operation.retry_count++;
    
    if (operation.retry_count >= operation.max_retries) {
      // Move to failed queue or notify user
      console.error('Max retries exceeded for operation:', operation.id);
      // TODO: Notify user of sync failure
      await this.removeFromQueue(operation.id);
    } else {
      // Update retry count
      await store.put(operation);
    }
  }
  
  /**
   * Remove operation from queue
   */
  async removeFromQueue(operationId) {
    const db = await initDB();
    const tx = db.transaction(['sync_queue'], 'readwrite');
    const store = tx.objectStore('sync_queue');
    await store.delete(operationId);
  }
}

// Listen for online/offline events
window.addEventListener('online', () => {
  console.log('Connection restored. Starting sync...');
  syncManager.startSync();
});

window.addEventListener('offline', () => {
  console.log('Connection lost. Switching to offline mode.');
});
```

### Conflict Resolution

```javascript
class ConflictResolver {
  /**
   * Resolve conflicts when syncing local changes with server
   */
  async resolveConflict(localData, serverData, resource) {
    // Strategy 1: Last Write Wins (LWW)
    if (localData.updated_at > serverData.updated_at) {
      return { resolution: 'USE_LOCAL', data: localData };
    } else {
      return { resolution: 'USE_SERVER', data: serverData };
    }
    
    // Strategy 2: Merge (for specific fields)
    // Example: Merge emergency responses
    if (resource === 'emergency_responses') {
      return {
        resolution: 'MERGE',
        data: this.mergeResponses(localData, serverData)
      };
    }
    
    // Strategy 3: User Decision
    // For critical data, ask user to resolve
    if (resource === 'farm_plots') {
      return {
        resolution: 'USER_DECISION',
        localData: localData,
        serverData: serverData
      };
    }
  }
  
  mergeResponses(local, server) {
    // Combine responses from both sources
    const merged = { ...server };
    merged.responses = [
      ...server.responses,
      ...local.responses.filter(lr => 
        !server.responses.some(sr => sr.id === lr.id)
      )
    ];
    return merged;
  }
}
```

---


## WhatsApp & SMS Integration Architecture

### WhatsApp Business API Integration

```javascript
class WhatsAppService {
  constructor() {
    this.client = new TwilioClient(
      process.env.TWILIO_ACCOUNT_SID,
      process.env.TWILIO_AUTH_TOKEN
    );
    this.whatsappNumber = process.env.TWILIO_WHATSAPP_NUMBER;
  }
  
  /**
   * Send emergency alert via WhatsApp
   */
  async sendEmergencyAlert(recipient, emergency) {
    // Check if user has opted in to WhatsApp
    if (!recipient.whatsapp_opt_in) {
      throw new Error('User has not opted in to WhatsApp notifications');
    }
    
    // Use approved template message
    const templateSid = 'HX...'; // Template SID from Twilio
    
    const message = await this.client.messages.create({
      from: `whatsapp:${this.whatsappNumber}`,
      to: `whatsapp:${recipient.phone}`,
      contentSid: templateSid,
      contentVariables: JSON.stringify({
        1: emergency.type, // Emergency type
        2: recipient.name, // Recipient name
        3: emergency.distance_km, // Distance
        4: emergency.farmer_name, // Farmer name
        5: emergency.location_link // Map link
      })
    });
    
    // Track delivery status
    await this.trackDeliveryStatus(message.sid, emergency.id, recipient.id);
    
    return message;
  }
  
  /**
   * Send rich media message with image
   */
  async sendRichMediaAlert(recipient, emergency) {
    const messageBody = this.formatEmergencyMessage(emergency, recipient.language);
    
    const message = await this.client.messages.create({
      from: `whatsapp:${this.whatsappNumber}`,
      to: `whatsapp:${recipient.phone}`,
      body: messageBody,
      mediaUrl: emergency.images.map(img => img.url)
    });
    
    return message;
  }
  
  /**
   * Send interactive message with buttons
   */
  async sendInteractiveAlert(recipient, emergency) {
    // Note: Interactive messages require WhatsApp Business API (not Twilio sandbox)
    const interactiveMessage = {
      type: 'button',
      body: {
        text: this.formatEmergencyMessage(emergency, recipient.language)
      },
      action: {
        buttons: [
          {
            type: 'reply',
            reply: {
              id: `ack_${emergency.id}`,
              title: 'Acknowledge'
            }
          },
          {
            type: 'reply',
            reply: {
              id: `respond_${emergency.id}`,
              title: 'I am responding'
            }
          }
        ]
      }
    };
    
    // Send via WhatsApp Business API
    return await this.sendWhatsAppBusinessMessage(
      recipient.phone,
      interactiveMessage
    );
  }
  
  /**
   * Handle incoming WhatsApp messages (webhooks)
   */
  async handleIncomingMessage(webhookData) {
    const from = webhookData.From.replace('whatsapp:', '');
    const body = webhookData.Body;
    const messageId = webhookData.MessageSid;
    
    // Parse message intent
    if (body.toLowerCase().includes('emergency')) {
      // User wants to raise emergency via WhatsApp
      return await this.handleEmergencyRaising(from);
    } else if (body.startsWith('ack_')) {
      // User acknowledged emergency
      const emergencyId = body.split('_')[1];
      return await this.handleAcknowledgment(from, emergencyId);
    }
    
    // Default response
    return await this.sendHelpMessage(from);
  }
  
  /**
   * Track message delivery status
   */
  async trackDeliveryStatus(messageSid, emergencyId, recipientId) {
    // Poll Twilio API for status updates
    const checkStatus = async () => {
      const message = await this.client.messages(messageSid).fetch();
      
      await updateNotificationStatus(emergencyId, recipientId, {
        status: message.status, // sent, delivered, read, failed
        error_code: message.errorCode,
        error_message: message.errorMessage
      });
      
      // If not final status, check again in 5 seconds
      if (['queued', 'sending', 'sent'].includes(message.status)) {
        setTimeout(checkStatus, 5000);
      }
    };
    
    checkStatus();
  }
  
  /**
   * Format emergency message in local language
   */
  formatEmergencyMessage(emergency, language) {
    const templates = {
      en: `🚨 EMERGENCY ALERT 🚨\n\nType: ${emergency.type}\nSeverity: ${emergency.severity}\nDistance: ${emergency.distance_km} km from your farm\n\nFarmer: ${emergency.farmer_name}\nLocation: ${emergency.location_link}\n\nPlease respond if you can help.`,
      
      hi: `🚨 आपातकालीन चेतावनी 🚨\n\nप्रकार: ${emergency.type}\nगंभीरता: ${emergency.severity}\nदूरी: आपके खेत से ${emergency.distance_km} किमी\n\nकिसान: ${emergency.farmer_name}\nस्थान: ${emergency.location_link}\n\nकृपया जवाब दें यदि आप मदद कर सकते हैं।`,
      
      kn: `🚨 ತುರ್ತು ಎಚ್ಚರಿಕೆ 🚨\n\nಪ್ರಕಾರ: ${emergency.type}\nತೀವ್ರತೆ: ${emergency.severity}\nದೂರ: ನಿಮ್ಮ ಹೊಲದಿಂದ ${emergency.distance_km} ಕಿಮೀ\n\nರೈತ: ${emergency.farmer_name}\nಸ್ಥಳ: ${emergency.location_link}\n\nನೀವು ಸಹಾಯ ಮಾಡಬಹುದಾದರೆ ದಯವಿಟ್ಟು ಪ್ರತಿಕ್ರಿಯಿಸಿ.`
    };
    
    return templates[language] || templates['en'];
  }
}
```

### SMS Gateway Integration

```javascript
class SMSService {
  constructor() {
    this.client = new TwilioClient(
      process.env.TWILIO_ACCOUNT_SID,
      process.env.TWILIO_AUTH_TOKEN
    );
    this.smsNumber = process.env.TWILIO_SMS_NUMBER;
  }
  
  /**
   * Send emergency alert via SMS
   */
  async sendEmergencyAlert(recipient, emergency) {
    const messageBody = this.formatSMSMessage(emergency, recipient.language);
    
    const message = await this.client.messages.create({
      from: this.smsNumber,
      to: recipient.phone,
      body: messageBody
    });
    
    // Track delivery
    await this.trackDeliveryStatus(message.sid, emergency.id, recipient.id);
    
    return message;
  }
  
  /**
   * Send OTP for authentication
   */
  async sendOTP(phone, otp) {
    const message = await this.client.messages.create({
      from: this.smsNumber,
      to: phone,
      body: `Your AgriSphere verification code is: ${otp}. Valid for 10 minutes. Do not share this code.`
    });
    
    return message;
  }
  
  /**
   * Format SMS message (160 character limit consideration)
   */
  formatSMSMessage(emergency, language) {
    // Keep it concise for SMS
    const templates = {
      en: `ALERT: ${emergency.type} ${emergency.distance_km}km away. Farmer: ${emergency.farmer_name}. Location: ${emergency.location_link}`,
      
      hi: `चेतावनी: ${emergency.type} ${emergency.distance_km}किमी दूर। किसान: ${emergency.farmer_name}। स्थान: ${emergency.location_link}`,
      
      kn: `ಎಚ್ಚರಿಕೆ: ${emergency.type} ${emergency.distance_km}ಕಿಮೀ ದೂರ। ರೈತ: ${emergency.farmer_name}। ಸ್ಥಳ: ${emergency.location_link}`
    };
    
    return templates[language] || templates['en'];
  }
  
  /**
   * Handle incoming SMS (webhooks)
   */
  async handleIncomingSMS(webhookData) {
    const from = webhookData.From;
    const body = webhookData.Body.trim().toUpperCase();
    
    // Simple command parsing
    if (body === 'HELP') {
      return await this.sendHelpSMS(from);
    } else if (body.startsWith('EMERGENCY')) {
      return await this.handleEmergencyViaSMS(from, body);
    } else if (body.startsWith('ACK')) {
      const emergencyId = body.split(' ')[1];
      return await this.handleAcknowledgment(from, emergencyId);
    }
    
    // Default response
    return await this.sendHelpSMS(from);
  }
}
```

### Multi-Channel Notification Orchestrator

```javascript
class NotificationOrchestrator {
  constructor() {
    this.whatsappService = new WhatsAppService();
    this.smsService = new SMSService();
    this.pushService = new PushNotificationService();
  }
  
  /**
   * Send notification via all applicable channels
   */
  async sendMultiChannelNotification(recipients, emergency) {
    const results = [];
    
    for (const recipient of recipients) {
      const channels = this.determineChannels(recipient);
      
      // Send in parallel across channels
      const promises = channels.map(channel => {
        switch (channel) {
          case 'WHATSAPP':
            return this.whatsappService.sendEmergencyAlert(recipient, emergency)
              .catch(err => this.handleChannelFailure('WHATSAPP', recipient, err));
          
          case 'SMS':
            return this.smsService.sendEmergencyAlert(recipient, emergency)
              .catch(err => this.handleChannelFailure('SMS', recipient, err));
          
          case 'PUSH':
            return this.pushService.sendEmergencyAlert(recipient, emergency)
              .catch(err => this.handleChannelFailure('PUSH', recipient, err));
          
          default:
            return Promise.resolve();
        }
      });
      
      const channelResults = await Promise.allSettled(promises);
      results.push({
        recipient_id: recipient.id,
        channels: channelResults
      });
    }
    
    return results;
  }
  
  /**
   * Determine which channels to use for a recipient
   */
  determineChannels(recipient) {
    const channels = [];
    
    // WhatsApp (if opted in)
    if (recipient.whatsapp_opt_in) {
      channels.push('WHATSAPP');
    }
    
    // SMS (always, as fallback)
    channels.push('SMS');
    
    // Push (if app installed and notifications enabled)
    if (recipient.push_token && recipient.notification_enabled) {
      channels.push('PUSH');
    }
    
    return channels;
  }
  
  /**
   * Handle channel failure with fallback
   */
  async handleChannelFailure(channel, recipient, error) {
    console.error(`${channel} failed for recipient ${recipient.id}:`, error);
    
    // If WhatsApp fails, fallback to SMS
    if (channel === 'WHATSAPP') {
      console.log('Falling back to SMS...');
      return await this.smsService.sendEmergencyAlert(recipient, emergency);
    }
    
    // Log failure
    await logNotificationFailure({
      channel,
      recipient_id: recipient.id,
      error: error.message
    });
  }
}
```

---

## AWS Deployment Strategy

### Infrastructure Architecture

```yaml
# AWS Services Used

Compute:
  - EKS (Elastic Kubernetes Service): Microservices orchestration
  - Lambda: Serverless functions (image processing, scheduled tasks)
  - EC2: Bastion hosts, CI/CD runners

Storage:
  - RDS PostgreSQL: Primary database (Multi-AZ)
  - ElastiCache Redis: Caching layer
  - S3: Object storage (images, ML models, backups)
  - EFS: Shared file system (if needed)

Networking:
  - VPC: Isolated network
  - ALB (Application Load Balancer): Traffic distribution
  - CloudFront: CDN for static assets and API caching
  - Route 53: DNS management

Messaging:
  - SQS: Message queues
  - SNS: Pub/sub notifications
  - EventBridge: Event routing

AI/ML:
  - SageMaker: Model training and deployment (optional)
  - Lambda + EFS: Serverless ML inference

Monitoring:
  - CloudWatch: Logs, metrics, alarms
  - X-Ray: Distributed tracing
  - CloudTrail: Audit logs

Security:
  - IAM: Access management
  - Secrets Manager: Credentials storage
  - WAF: Web application firewall
  - Shield: DDoS protection
```

### Kubernetes Deployment

```yaml
# k8s/deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: emergency-service
  namespace: agrisphere
spec:
  replicas: 3
  selector:
    matchLabels:
      app: emergency-service
  template:
    metadata:
      labels:
        app: emergency-service
    spec:
      containers:
      - name: emergency-service
        image: agrisphere/emergency-service:latest
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-credentials
              key: url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: emergency-service
  namespace: agrisphere
spec:
  selector:
    app: emergency-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: emergency-service-hpa
  namespace: agrisphere
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: emergency-service
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Terraform Infrastructure as Code

```hcl
# terraform/main.tf

provider "aws" {
  region = var.aws_region
}

# VPC
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  
  name = "agrisphere-vpc"
  cidr = "10.0.0.0/16"
  
  azs             = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  
  enable_nat_gateway = true
  enable_vpn_gateway = false
  
  tags = {
    Environment = var.environment
    Project     = "AgriSphere"
  }
}

# EKS Cluster
module "eks" {
  source = "terraform-aws-modules/eks/aws"
  
  cluster_name    = "agrisphere-${var.environment}"
  cluster_version = "1.28"
  
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets
  
  eks_managed_node_groups = {
    general = {
      desired_size = 3
      min_size     = 2
      max_size     = 10
      
      instance_types = ["t3.medium"]
      capacity_type  = "ON_DEMAND"
    }
    
    ml_inference = {
      desired_size = 2
      min_size     = 1
      max_size     = 5
      
      instance_types = ["c5.xlarge"]
      capacity_type  = "SPOT"
      
      labels = {
        workload = "ml-inference"
      }
      
      taints = [{
        key    = "ml-inference"
        value  = "true"
        effect = "NoSchedule"
      }]
    }
  }
}

# RDS PostgreSQL
resource "aws_db_instance" "postgres" {
  identifier = "agrisphere-${var.environment}"
  
  engine         = "postgres"
  engine_version = "15.4"
  instance_class = "db.t3.medium"
  
  allocated_storage     = 100
  max_allocated_storage = 1000
  storage_type          = "gp3"
  storage_encrypted     = true
  
  db_name  = "agrisphere"
  username = var.db_username
  password = var.db_password
  
  multi_az               = true
  publicly_accessible    = false
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"
  
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  
  tags = {
    Environment = var.environment
  }
}

# ElastiCache Redis
resource "aws_elasticache_cluster" "redis" {
  cluster_id           = "agrisphere-${var.environment}"
  engine               = "redis"
  engine_version       = "7.0"
  node_type            = "cache.t3.medium"
  num_cache_nodes      = 1
  parameter_group_name = "default.redis7"
  port                 = 6379
  
  subnet_group_name    = aws_elasticache_subnet_group.main.name
  security_group_ids   = [aws_security_group.redis.id]
  
  tags = {
    Environment = var.environment
  }
}

# S3 Buckets
resource "aws_s3_bucket" "images" {
  bucket = "agrisphere-images-${var.environment}"
  
  tags = {
    Environment = var.environment
    Purpose     = "User uploaded images"
  }
}

resource "aws_s3_bucket_versioning" "images" {
  bucket = aws_s3_bucket.images.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "images" {
  bucket = aws_s3_bucket.images.id
  
  rule {
    id     = "compress-old-images"
    status = "Enabled"
    
    transition {
      days          = 180
      storage_class = "GLACIER"
    }
  }
}

# CloudFront Distribution
resource "aws_cloudfront_distribution" "main" {
  enabled = true
  
  origin {
    domain_name = aws_s3_bucket.images.bucket_regional_domain_name
    origin_id   = "S3-images"
    
    s3_origin_config {
      origin_access_identity = aws_cloudfront_origin_access_identity.main.cloudfront_access_identity_path
    }
  }
  
  origin {
    domain_name = aws_lb.main.dns_name
    origin_id   = "ALB-api"
    
    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }
  
  default_cache_behavior {
    target_origin_id = "ALB-api"
    
    allowed_methods = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods  = ["GET", "HEAD", "OPTIONS"]
    
    forwarded_values {
      query_string = true
      headers      = ["Authorization", "Accept-Language"]
      
      cookies {
        forward = "none"
      }
    }
    
    viewer_protocol_policy = "redirect-to-https"
    min_ttl                = 0
    default_ttl            = 3600
    max_ttl                = 86400
  }
  
  restrictions {
    geo_restriction {
      restriction_type = "whitelist"
      locations        = ["IN"] # India only
    }
  }
  
  viewer_certificate {
    acm_certificate_arn = var.acm_certificate_arn
    ssl_support_method  = "sni-only"
  }
}
```

---

## Monitoring, Logging, and Reliability

### Observability Stack

```yaml
# Prometheus + Grafana Setup

# prometheus-config.yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__

  - job_name: 'emergency-service'
    static_configs:
      - targets: ['emergency-service:3000']
    metrics_path: '/metrics'

  - job_name: 'ml-inference-service'
    static_configs:
      - targets: ['ml-inference-service:8000']
    metrics_path: '/metrics'
```

### Application Metrics

```javascript
// metrics.js - Prometheus metrics for Node.js services

const promClient = require('prom-client');

// Create a Registry
const register = new promClient.Registry();

// Add default metrics
promClient.collectDefaultMetrics({ register });

// Custom metrics
const emergencyCounter = new promClient.Counter({
  name: 'emergencies_total',
  help: 'Total number of emergencies raised',
  labelNames: ['type', 'severity', 'status'],
  registers: [register]
});

const emergencyResponseTime = new promClient.Histogram({
  name: 'emergency_response_time_seconds',
  help: 'Time taken to respond to emergencies',
  labelNames: ['type'],
  buckets: [60, 300, 600, 1800, 3600], // 1min, 5min, 10min, 30min, 1hour
  registers: [register]
});

const notificationDeliveryRate = new promClient.Gauge({
  name: 'notification_delivery_rate',
  help: 'Percentage of notifications successfully delivered',
  labelNames: ['channel'],
  registers: [register]
});

const aiInferenceLatency = new promClient.Histogram({
  name: 'ai_inference_latency_seconds',
  help: 'AI model inference latency',
  labelNames: ['model'],
  buckets: [0.1, 0.5, 1, 2, 5],
  registers: [register]
});

const databaseQueryDuration = new promClient.Histogram({
  name: 'database_query_duration_seconds',
  help: 'Database query execution time',
  labelNames: ['query_type'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1],
  registers: [register]
});

// Expose metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});

module.exports = {
  emergencyCounter,
  emergencyResponseTime,
  notificationDeliveryRate,
  aiInferenceLatency,
  databaseQueryDuration
};
```

### Structured Logging

```javascript
// logger.js - Winston logger configuration

const winston = require('winston');
const { ElasticsearchTransport } = require('winston-elasticsearch');

const esTransportOpts = {
  level: 'info',
  clientOpts: {
    node: process.env.ELASTICSEARCH_URL,
    auth: {
      username: process.env.ELASTICSEARCH_USERNAME,
      password: process.env.ELASTICSEARCH_PASSWORD
    }
  },
  index: 'agrisphere-logs'
};

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: {
    service: process.env.SERVICE_NAME,
    environment: process.env.ENVIRONMENT
  },
  transports: [
    // Console output
    new winston.transports.Console({
      format: winston.format.combine(
        winston.format.colorize(),
        winston.format.simple()
      )
    }),
    
    // Elasticsearch (production)
    ...(process.env.NODE_ENV === 'production' 
      ? [new ElasticsearchTransport(esTransportOpts)]
      : []
    )
  ]
});

// Log emergency events
logger.logEmergency = (action, emergency, metadata = {}) => {
  logger.info('Emergency event', {
    action, // 'CREATED', 'ACKNOWLEDGED', 'RESOLVED'
    emergency_id: emergency.id,
    type: emergency.type,
    severity: emergency.severity,
    farmer_id: emergency.farmer_id,
    location: emergency.location,
    ...metadata
  });
};

// Log AI inference
logger.logAIInference = (model, input, output, latency) => {
  logger.info('AI inference', {
    model,
    input_size: JSON.stringify(input).length,
    output,
    latency_ms: latency,
    timestamp: new Date().toISOString()
  });
};

module.exports = logger;
```

### Health Checks

```javascript
// health.js - Health check endpoints

const express = require('express');
const router = express.Router();

// Liveness probe - is the service running?
router.get('/health', (req, res) => {
  res.status(200).json({
    status: 'UP',
    timestamp: new Date().toISOString()
  });
});

// Readiness probe - is the service ready to accept traffic?
router.get('/ready', async (req, res) => {
  const checks = {
    database: await checkDatabase(),
    redis: await checkRedis(),
    messageQueue: await checkMessageQueue()
  };
  
  const allHealthy = Object.values(checks).every(check => check.healthy);
  
  res.status(allHealthy ? 200 : 503).json({
    status: allHealthy ? 'READY' : 'NOT_READY',
    checks,
    timestamp: new Date().toISOString()
  });
});

async function checkDatabase() {
  try {
    await db.query('SELECT 1');
    return { healthy: true };
  } catch (error) {
    return { healthy: false, error: error.message };
  }
}

async function checkRedis() {
  try {
    await redis.ping();
    return { healthy: true };
  } catch (error) {
    return { healthy: false, error: error.message };
  }
}

async function checkMessageQueue() {
  try {
    // Check RabbitMQ connection
    const isConnected = rabbitMQ.connection.isConnected();
    return { healthy: isConnected };
  } catch (error) {
    return { healthy: false, error: error.message };
  }
}

module.exports = router;
```

---


## Failover Strategy

### Database Failover

```yaml
# RDS Multi-AZ Automatic Failover
# - Primary DB in ap-south-1a
# - Standby replica in ap-south-1b
# - Automatic failover in 60-120 seconds
# - No data loss (synchronous replication)

# Application-level connection handling
database:
  connection_pool:
    min: 5
    max: 20
    idle_timeout: 10000
    connection_timeout: 5000
    
  retry_strategy:
    max_attempts: 3
    initial_delay_ms: 100
    max_delay_ms: 2000
    exponential_backoff: true
    
  health_check:
    interval_seconds: 30
    timeout_seconds: 5
```

### Redis Failover

```yaml
# ElastiCache Redis Cluster Mode
# - Primary node + 2 read replicas
# - Automatic failover with Redis Sentinel
# - Failover time: 30-60 seconds

redis:
  cluster_mode: enabled
  num_node_groups: 3
  replicas_per_node_group: 1
  
  client_config:
    retry_strategy:
      max_attempts: 5
      delay_ms: 50
    
    # Fallback to database if Redis unavailable
    fallback_enabled: true
```

### Service Failover

```javascript
// Circuit Breaker Pattern

const CircuitBreaker = require('opossum');

const options = {
  timeout: 3000, // If function takes longer than 3 seconds, trigger failure
  errorThresholdPercentage: 50, // Open circuit if 50% of requests fail
  resetTimeout: 30000 // Try again after 30 seconds
};

// Wrap external service calls
const mlInferenceBreaker = new CircuitBreaker(callMLInferenceService, options);

mlInferenceBreaker.fallback(() => {
  // Fallback: Use rule-based classification
  return ruleBasedClassification();
});

mlInferenceBreaker.on('open', () => {
  logger.error('ML Inference circuit breaker opened');
  alertOps('ML Inference service is down');
});

mlInferenceBreaker.on('halfOpen', () => {
  logger.info('ML Inference circuit breaker half-open, testing...');
});

mlInferenceBreaker.on('close', () => {
  logger.info('ML Inference circuit breaker closed, service recovered');
});

// Usage
async function detectDisease(image) {
  try {
    return await mlInferenceBreaker.fire(image);
  } catch (error) {
    logger.error('Disease detection failed', { error });
    throw error;
  }
}
```

### Multi-Region Disaster Recovery

```yaml
# Disaster Recovery Strategy

Primary Region: ap-south-1 (Mumbai)
DR Region: ap-southeast-1 (Singapore)

RTO (Recovery Time Objective): 4 hours
RPO (Recovery Point Objective): 1 hour

Components:
  Database:
    - Cross-region read replica in DR region
    - Automated snapshots every 6 hours
    - Transaction logs backed up every 15 minutes
    
  Object Storage (S3):
    - Cross-region replication enabled
    - Replication time: < 15 minutes
    
  Application:
    - Docker images in ECR (replicated to DR region)
    - Infrastructure as Code (Terraform) for quick rebuild
    - Standby EKS cluster (minimal capacity)
    
  DNS:
    - Route 53 health checks
    - Automatic failover to DR region
    - TTL: 60 seconds

Failover Procedure:
  1. Detect primary region failure (automated monitoring)
  2. Promote DR database replica to primary
  3. Scale up DR EKS cluster
  4. Update Route 53 to point to DR region
  5. Verify all services operational
  6. Notify users of temporary degradation (if any)

Failback Procedure:
  1. Verify primary region fully recovered
  2. Sync data from DR to primary
  3. Scale up primary region
  4. Gradual traffic shift (10% → 50% → 100%)
  5. Scale down DR region to standby
```

---

## Data Pipeline Architecture

### Real-Time Data Ingestion

```
┌─────────────────────────────────────────────────────────────────┐
│                    DATA SOURCES                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  User Actions  │  External APIs  │  IoT Sensors (Future)        │
│  (App/Web)     │  (Agmarknet,    │  (Soil, Weather)            │
│                │   IMD, etc.)    │                              │
└────────┬───────────────┬─────────────────┬──────────────────────┘
         │               │                 │
         │               │                 │
         ▼               ▼                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    INGESTION LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  API Gateway  │  AWS Lambda     │  Kinesis Data Streams         │
│  (REST/WS)    │  (Scheduled)    │  (High throughput)            │
│                                                                  │
└────────┬────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    STREAM PROCESSING                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  AWS Kinesis Data Analytics / Apache Flink                      │
│  - Real-time aggregations                                       │
│  - Anomaly detection                                            │
│  - Event enrichment                                             │
│                                                                  │
└────────┬────────────────────────────────────────────────────────┘
         │
         ├─────────────────┬─────────────────┬──────────────────┐
         ▼                 ▼                 ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  PostgreSQL  │  │ TimescaleDB  │  │  S3 Data     │  │ Elasticsearch│
│  (OLTP)      │  │ (Time-series)│  │  Lake        │  │ (Search)     │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
```

### Batch Processing Pipeline

```python
# Apache Airflow DAG for daily batch processing

from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.providers.postgres.operators.postgres import PostgresOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'agrisphere',
    'depends_on_past': False,
    'start_date': datetime(2026, 1, 1),
    'email_on_failure': True,
    'email_on_retry': False,
    'retries': 3,
    'retry_delay': timedelta(minutes=5)
}

dag = DAG(
    'daily_data_pipeline',
    default_args=default_args,
    description='Daily data processing and model retraining',
    schedule_interval='0 2 * * *',  # 2 AM daily
    catchup=False
)

# Task 1: Fetch latest mandi prices
fetch_prices = PythonOperator(
    task_id='fetch_mandi_prices',
    python_callable=fetch_agmarknet_prices,
    dag=dag
)

# Task 2: Fetch weather data
fetch_weather = PythonOperator(
    task_id='fetch_weather_data',
    python_callable=fetch_imd_weather,
    dag=dag
)

# Task 3: Clean and validate data
clean_data = PythonOperator(
    task_id='clean_and_validate',
    python_callable=clean_and_validate_data,
    dag=dag
)

# Task 4: Update price forecasting model
update_forecast_model = PythonOperator(
    task_id='update_forecast_model',
    python_callable=retrain_price_forecast_model,
    dag=dag
)

# Task 5: Generate daily analytics
generate_analytics = PostgresOperator(
    task_id='generate_daily_analytics',
    postgres_conn_id='agrisphere_db',
    sql='''
        INSERT INTO daily_analytics (date, metric, value)
        SELECT 
            CURRENT_DATE,
            'total_emergencies',
            COUNT(*)
        FROM emergencies
        WHERE DATE(created_at) = CURRENT_DATE;
        
        INSERT INTO daily_analytics (date, metric, value)
        SELECT 
            CURRENT_DATE,
            'avg_response_time',
            AVG(response_time_minutes)
        FROM emergencies
        WHERE DATE(created_at) = CURRENT_DATE
        AND status = 'RESOLVED';
    ''',
    dag=dag
)

# Task 6: Archive old data
archive_old_data = PythonOperator(
    task_id='archive_old_data',
    python_callable=archive_to_s3,
    dag=dag
)

# Task dependencies
[fetch_prices, fetch_weather] >> clean_data >> update_forecast_model
clean_data >> generate_analytics >> archive_old_data
```

### ML Model Training Pipeline

```python
# ml_pipeline.py - Model training and deployment pipeline

import mlflow
import mlflow.tensorflow
from sklearn.model_selection import train_test_split
from tensorflow import keras

class MLPipeline:
    def __init__(self, model_name, experiment_name):
        self.model_name = model_name
        self.experiment_name = experiment_name
        mlflow.set_experiment(experiment_name)
    
    def train_disease_detection_model(self):
        """
        Train disease detection model with MLflow tracking
        """
        with mlflow.start_run():
            # Log parameters
            mlflow.log_param("model_architecture", "EfficientNet-B3")
            mlflow.log_param("input_size", "224x224")
            mlflow.log_param("batch_size", 32)
            mlflow.log_param("epochs", 50)
            
            # Load and preprocess data
            X, y = self.load_training_data()
            X_train, X_val, y_train, y_val = train_test_split(
                X, y, test_size=0.15, stratify=y
            )
            
            # Build model
            model = self.build_model()
            
            # Train
            history = model.fit(
                X_train, y_train,
                validation_data=(X_val, y_val),
                epochs=50,
                batch_size=32,
                callbacks=[
                    keras.callbacks.EarlyStopping(patience=5),
                    keras.callbacks.ReduceLROnPlateau(patience=3)
                ]
            )
            
            # Evaluate
            test_loss, test_accuracy = model.evaluate(X_val, y_val)
            
            # Log metrics
            mlflow.log_metric("test_accuracy", test_accuracy)
            mlflow.log_metric("test_loss", test_loss)
            mlflow.log_metric("final_train_accuracy", history.history['accuracy'][-1])
            
            # Log model
            mlflow.tensorflow.log_model(model, "model")
            
            # Convert to TensorFlow Lite
            tflite_model = self.convert_to_tflite(model)
            
            # Save TFLite model
            with open("model.tflite", "wb") as f:
                f.write(tflite_model)
            
            mlflow.log_artifact("model.tflite")
            
            # Register model if accuracy threshold met
            if test_accuracy > 0.85:
                mlflow.register_model(
                    f"runs:/{mlflow.active_run().info.run_id}/model",
                    self.model_name
                )
                
                # Deploy to production
                self.deploy_model(tflite_model)
            
            return model, test_accuracy
    
    def deploy_model(self, tflite_model):
        """
        Deploy model to S3 for mobile app download
        """
        s3_client = boto3.client('s3')
        
        # Upload to S3
        s3_client.put_object(
            Bucket='agrisphere-ml-models',
            Key=f'{self.model_name}/latest/model.tflite',
            Body=tflite_model,
            ContentType='application/octet-stream'
        )
        
        # Update model version in database
        update_model_version(self.model_name, mlflow.active_run().info.run_id)
        
        logger.info(f"Model {self.model_name} deployed successfully")
```

---

## Security Architecture

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION FLOW                           │
└─────────────────────────────────────────────────────────────────┘

1. User Registration:
   User → POST /api/v1/auth/register {phone, name}
   ↓
   Server generates 6-digit OTP
   ↓
   OTP sent via SMS
   ↓
   User → POST /api/v1/auth/verify-otp {phone, otp}
   ↓
   Server validates OTP
   ↓
   Server generates JWT (access token + refresh token)
   ↓
   Return tokens to client

2. Subsequent Login:
   User → POST /api/v1/auth/login {phone}
   ↓
   Server sends OTP
   ↓
   User → POST /api/v1/auth/verify-otp {phone, otp}
   ↓
   Return JWT tokens

3. API Request with Authentication:
   User → GET /api/v1/emergencies
   Header: Authorization: Bearer <access_token>
   ↓
   API Gateway validates JWT
   ↓
   If valid: Forward to service
   If expired: Return 401 Unauthorized
   ↓
   User → POST /api/v1/auth/refresh-token {refresh_token}
   ↓
   Return new access token

4. Token Expiry:
   Access Token: 7 days
   Refresh Token: 30 days
   OTP: 10 minutes
```

### Authorization (RBAC)

```javascript
// rbac.js - Role-Based Access Control

const ROLES = {
  FARMER: 'FARMER',
  AUTHORITY: 'AUTHORITY',
  ADMIN: 'ADMIN',
  SUPER_ADMIN: 'SUPER_ADMIN'
};

const PERMISSIONS = {
  // Emergency permissions
  CREATE_EMERGENCY: 'emergency:create',
  VIEW_EMERGENCY: 'emergency:view',
  RESPOND_EMERGENCY: 'emergency:respond',
  RESOLVE_EMERGENCY: 'emergency:resolve',
  DELETE_EMERGENCY: 'emergency:delete',
  
  // Diagnosis permissions
  CREATE_DIAGNOSIS: 'diagnosis:create',
  VIEW_DIAGNOSIS: 'diagnosis:view',
  
  // Authority permissions
  VIEW_DASHBOARD: 'dashboard:view',
  ASSIGN_EMERGENCY: 'emergency:assign',
  VIEW_ANALYTICS: 'analytics:view',
  
  // Admin permissions
  MANAGE_USERS: 'users:manage',
  MANAGE_AUTHORITIES: 'authorities:manage',
  VIEW_SYSTEM_LOGS: 'logs:view'
};

const ROLE_PERMISSIONS = {
  [ROLES.FARMER]: [
    PERMISSIONS.CREATE_EMERGENCY,
    PERMISSIONS.VIEW_EMERGENCY,
    PERMISSIONS.RESPOND_EMERGENCY,
    PERMISSIONS.CREATE_DIAGNOSIS,
    PERMISSIONS.VIEW_DIAGNOSIS
  ],
  
  [ROLES.AUTHORITY]: [
    PERMISSIONS.VIEW_EMERGENCY,
    PERMISSIONS.RESPOND_EMERGENCY,
    PERMISSIONS.RESOLVE_EMERGENCY,
    PERMISSIONS.VIEW_DASHBOARD,
    PERMISSIONS.ASSIGN_EMERGENCY,
    PERMISSIONS.VIEW_ANALYTICS
  ],
  
  [ROLES.ADMIN]: [
    ...Object.values(PERMISSIONS).filter(p => !p.startsWith('system:')),
    PERMISSIONS.MANAGE_USERS,
    PERMISSIONS.MANAGE_AUTHORITIES
  ],
  
  [ROLES.SUPER_ADMIN]: Object.values(PERMISSIONS)
};

// Middleware
function authorize(requiredPermission) {
  return (req, res, next) => {
    const user = req.user; // Set by authentication middleware
    
    if (!user) {
      return res.status(401).json({ error: 'Unauthorized' });
    }
    
    const userPermissions = ROLE_PERMISSIONS[user.role] || [];
    
    if (!userPermissions.includes(requiredPermission)) {
      return res.status(403).json({ error: 'Forbidden' });
    }
    
    next();
  };
}

// Usage
app.post('/api/v1/emergencies', 
  authenticate,
  authorize(PERMISSIONS.CREATE_EMERGENCY),
  createEmergency
);

app.get('/api/v1/authorities/dashboard',
  authenticate,
  authorize(PERMISSIONS.VIEW_DASHBOARD),
  getAuthorityDashboard
);
```

### Data Encryption

```javascript
// encryption.js - Data encryption utilities

const crypto = require('crypto');
const AWS = require('aws-sdk');

const kms = new AWS.KMS({ region: 'ap-south-1' });

class EncryptionService {
  constructor() {
    this.algorithm = 'aes-256-gcm';
    this.keyId = process.env.KMS_KEY_ID;
  }
  
  /**
   * Encrypt sensitive data using AWS KMS
   */
  async encryptWithKMS(plaintext) {
    const params = {
      KeyId: this.keyId,
      Plaintext: plaintext
    };
    
    const result = await kms.encrypt(params).promise();
    return result.CiphertextBlob.toString('base64');
  }
  
  /**
   * Decrypt data using AWS KMS
   */
  async decryptWithKMS(ciphertext) {
    const params = {
      CiphertextBlob: Buffer.from(ciphertext, 'base64')
    };
    
    const result = await kms.decrypt(params).promise();
    return result.Plaintext.toString('utf8');
  }
  
  /**
   * Encrypt data with AES-256-GCM
   */
  encrypt(plaintext, key) {
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipheriv(this.algorithm, key, iv);
    
    let encrypted = cipher.update(plaintext, 'utf8', 'hex');
    encrypted += cipher.final('hex');
    
    const authTag = cipher.getAuthTag();
    
    return {
      encrypted,
      iv: iv.toString('hex'),
      authTag: authTag.toString('hex')
    };
  }
  
  /**
   * Decrypt data with AES-256-GCM
   */
  decrypt(encrypted, key, iv, authTag) {
    const decipher = crypto.createDecipheriv(
      this.algorithm,
      key,
      Buffer.from(iv, 'hex')
    );
    
    decipher.setAuthTag(Buffer.from(authTag, 'hex'));
    
    let decrypted = decipher.update(encrypted, 'hex', 'utf8');
    decrypted += decipher.final('utf8');
    
    return decrypted;
  }
  
  /**
   * Hash password (for future password-based auth)
   */
  async hashPassword(password) {
    const salt = crypto.randomBytes(16).toString('hex');
    const hash = crypto.pbkdf2Sync(password, salt, 100000, 64, 'sha512').toString('hex');
    
    return { salt, hash };
  }
  
  /**
   * Verify password
   */
  async verifyPassword(password, salt, hash) {
    const verifyHash = crypto.pbkdf2Sync(password, salt, 100000, 64, 'sha512').toString('hex');
    return hash === verifyHash;
  }
}

module.exports = new EncryptionService();
```

### API Rate Limiting

```javascript
// rate-limiter.js

const Redis = require('ioredis');
const redis = new Redis(process.env.REDIS_URL);

class RateLimiter {
  /**
   * Token bucket algorithm for rate limiting
   */
  async checkRateLimit(userId, endpoint) {
    const key = `rate_limit:${userId}:${endpoint}`;
    
    // Different limits for different endpoints
    const limits = {
      '/api/v1/emergencies': { tokens: 10, window: 3600 }, // 10 per hour
      '/api/v1/diagnoses': { tokens: 50, window: 3600 }, // 50 per hour
      '/api/v1/prices': { tokens: 100, window: 60 }, // 100 per minute
      'default': { tokens: 100, window: 60 }
    };
    
    const limit = limits[endpoint] || limits['default'];
    
    // Get current token count
    const current = await redis.get(key);
    
    if (!current) {
      // First request, set token count
      await redis.setex(key, limit.window, limit.tokens - 1);
      return { allowed: true, remaining: limit.tokens - 1 };
    }
    
    const tokens = parseInt(current);
    
    if (tokens <= 0) {
      // Rate limit exceeded
      const ttl = await redis.ttl(key);
      return { 
        allowed: false, 
        remaining: 0,
        resetIn: ttl
      };
    }
    
    // Decrement token count
    await redis.decr(key);
    
    return { allowed: true, remaining: tokens - 1 };
  }
}

// Middleware
async function rateLimitMiddleware(req, res, next) {
  const userId = req.user?.id || req.ip;
  const endpoint = req.path;
  
  const rateLimiter = new RateLimiter();
  const result = await rateLimiter.checkRateLimit(userId, endpoint);
  
  // Set rate limit headers
  res.set('X-RateLimit-Remaining', result.remaining);
  
  if (!result.allowed) {
    res.set('X-RateLimit-Reset', result.resetIn);
    return res.status(429).json({
      error: 'Too many requests',
      message: `Rate limit exceeded. Try again in ${result.resetIn} seconds.`
    });
  }
  
  next();
}

module.exports = rateLimitMiddleware;
```

---

## Scalability Strategy

### Horizontal Scaling

```yaml
# Auto-scaling configuration

Kubernetes HPA (Horizontal Pod Autoscaler):
  - Scale based on CPU (70% threshold)
  - Scale based on memory (80% threshold)
  - Scale based on custom metrics (request rate, queue depth)
  - Min replicas: 3
  - Max replicas: 20
  - Scale up: Add 2 pods when threshold exceeded for 2 minutes
  - Scale down: Remove 1 pod when below threshold for 5 minutes

Database Scaling:
  - Read replicas: 2-5 (auto-scale based on read load)
  - Connection pooling: PgBouncer
  - Query optimization: Indexed queries, materialized views
  - Partitioning: Time-based partitioning for large tables

Cache Scaling:
  - Redis cluster mode with 3-9 shards
  - Read replicas per shard: 1-2
  - Cache-aside pattern for frequently accessed data
  - TTL-based expiration

Message Queue Scaling:
  - RabbitMQ cluster with 3-5 nodes
  - Queue sharding by emergency type
  - Consumer auto-scaling based on queue depth
  - Dead letter queues for failed messages
```

### Vertical Scaling

```yaml
# Instance sizing strategy

Development:
  API Services: t3.small (2 vCPU, 2 GB RAM)
  ML Inference: t3.medium (2 vCPU, 4 GB RAM)
  Database: db.t3.medium (2 vCPU, 4 GB RAM)

Staging:
  API Services: t3.medium (2 vCPU, 4 GB RAM)
  ML Inference: c5.large (2 vCPU, 4 GB RAM)
  Database: db.t3.large (2 vCPU, 8 GB RAM)

Production:
  API Services: t3.large (2 vCPU, 8 GB RAM)
  ML Inference: c5.xlarge (4 vCPU, 8 GB RAM)
  Database: db.r5.xlarge (4 vCPU, 32 GB RAM)

High Load (>100K users):
  API Services: t3.xlarge (4 vCPU, 16 GB RAM)
  ML Inference: c5.2xlarge (8 vCPU, 16 GB RAM)
  Database: db.r5.2xlarge (8 vCPU, 64 GB RAM)
```

### Database Optimization

```sql
-- Indexing strategy

-- Geospatial indexes
CREATE INDEX idx_farmers_location ON farmers USING GIST(location);
CREATE INDEX idx_emergencies_location ON emergencies USING GIST(location);

-- Composite indexes for common queries
CREATE INDEX idx_emergencies_status_created ON emergencies(status, created_at DESC);
CREATE INDEX idx_diagnoses_farmer_created ON diagnoses(farmer_id, created_at DESC);

-- Partial indexes for active records
CREATE INDEX idx_active_emergencies ON emergencies(created_at DESC) 
WHERE status IN ('ACTIVE', 'IN_PROGRESS');

-- Partitioning for large tables
CREATE TABLE emergencies_2026_q1 PARTITION OF emergencies
FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');

CREATE TABLE emergencies_2026_q2 PARTITION OF emergencies
FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');

-- Materialized views for analytics
CREATE MATERIALIZED VIEW daily_emergency_stats AS
SELECT 
    DATE(created_at) as date,
    type,
    COUNT(*) as count,
    AVG(response_time_minutes) as avg_response_time
FROM emergencies
WHERE status = 'RESOLVED'
GROUP BY DATE(created_at), type;

CREATE UNIQUE INDEX ON daily_emergency_stats(date, type);

-- Refresh materialized view daily
REFRESH MATERIALIZED VIEW CONCURRENTLY daily_emergency_stats;
```

### Caching Strategy

```javascript
// cache-strategy.js

const Redis = require('ioredis');
const redis = new Redis(process.env.REDIS_URL);

class CacheStrategy {
  /**
   * Cache-aside pattern
   */
  async get(key, fetchFunction, ttl = 3600) {
    // Try to get from cache
    const cached = await redis.get(key);
    
    if (cached) {
      return JSON.parse(cached);
    }
    
    // Cache miss, fetch from source
    const data = await fetchFunction();
    
    // Store in cache
    await redis.setex(key, ttl, JSON.stringify(data));
    
    return data;
  }
  
  /**
   * Write-through cache
   */
  async set(key, data, ttl = 3600) {
    // Write to database first
    await writeToDatabase(data);
    
    // Then update cache
    await redis.setex(key, ttl, JSON.stringify(data));
  }
  
  /**
   * Cache invalidation
   */
  async invalidate(pattern) {
    const keys = await redis.keys(pattern);
    
    if (keys.length > 0) {
      await redis.del(...keys);
    }
  }
}

// Usage examples

// Cache mandi prices (1 hour TTL)
async function getMandiPrices(commodity) {
  return await cacheStrategy.get(
    `prices:${commodity}`,
    () => fetchPricesFromAPI(commodity),
    3600
  );
}

// Cache user profile (24 hour TTL)
async function getUserProfile(userId) {
  return await cacheStrategy.get(
    `user:${userId}`,
    () => fetchUserFromDB(userId),
    86400
  );
}

// Invalidate cache on update
async function updateEmergency(emergencyId, updates) {
  await updateEmergencyInDB(emergencyId, updates);
  await cacheStrategy.invalidate(`emergency:${emergencyId}*`);
}
```

---

## Conclusion

This design document provides a comprehensive, production-ready architecture for the AgriSphere Emergency & Intelligence Network. The system is built on modern cloud-native principles with a focus on:

- **Resilience:** Multi-AZ deployment, automatic failover, circuit breakers
- **Scalability:** Horizontal and vertical scaling, auto-scaling policies
- **Performance:** Caching, database optimization, CDN
- **Security:** Encryption, authentication, authorization, rate limiting
- **Observability:** Comprehensive monitoring, logging, and alerting
- **Offline-First:** PWA with IndexedDB, background sync
- **AI-Powered:** Edge and cloud ML inference, continuous model improvement

The architecture supports the MVP requirements while providing a clear path for future expansion to 10M+ users across multiple countries.

**Next Steps:**
1. Infrastructure provisioning (Terraform)
2. CI/CD pipeline setup (GitHub Actions + ArgoCD)
3. Microservices development (Node.js + Python)
4. ML model training and optimization
5. Mobile app development (React Native PWA)
6. Integration testing and load testing
7. Security audit and penetration testing
8. Pilot deployment in 3 districts
9. User feedback and iteration
10. Gradual rollout to additional regions

---

**Document End**

*This design document is a living document and will be updated as the system evolves.*
