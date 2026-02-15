# Design Document: Sanskar - AI-Powered Short-Form Video Learning Platform

## 1. System Overview

Sanskar is an innovative dual-device platform that combines the engagement of short-form video content (reels-style) with AI-powered behavioral learning for children aged 3-8. The system architecture separates child consumption from parent control, enabling immersive learning experiences while providing comprehensive oversight.

**Core Architecture Principles:**
- Dual-device separation (child app + parent companion app)
- AWS-native infrastructure for scalability and AI capabilities
- Real-time synchronization and monitoring
- Offline-first design for uninterrupted learning
- AI-driven personalization at every layer

**Key Design Goals:**
- Sub-second video start time for instant gratification
- Seamless reels-style navigation (swipe-up for next video)
- Real-time parent monitoring without child awareness
- Scalable to millions of users on AWS infrastructure
- Cost-effective architecture optimized for competition demo

## 2. High-Level Architecture

### 2.1 System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                        CHILD DEVICE                              │
│  ┌────────────────────────────────────────────────────────┐    │
│  │           Child App (React Native / Flutter)            │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │    │
│  │  │ Reels Player │  │ Offline Mode │  │ Voice Control│ │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │    │
│  └────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ AWS IoT Core (Real-time Sync)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AWS CLOUD INFRASTRUCTURE                      │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                  API Gateway + Lambda                   │    │
│  └────────────────────────────────────────────────────────┘    │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  AI/ML Services                                         │    │
│  │  • Amazon Personalize (Recommendations)                │    │
│  │  • Amazon Polly (Voice Narration)                      │    │
│  │  • Amazon Rekognition (Content Moderation)             │    │
│  │  • AWS SageMaker (Behavioral Prediction)               │    │
│  │  • Amazon Transcribe (Voice Commands)                  │    │
│  └────────────────────────────────────────────────────────┘    │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  Storage & Delivery                                     │    │
│  │  • S3 (Video Storage)                                   │    │
│  │  • CloudFront (CDN)                                     │    │
│  │  • DynamoDB (User Data)                                 │    │
│  │  • RDS (Analytics)                                      │    │
│  └────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ REST API + WebSocket
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       PARENT DEVICE                              │
│  ┌────────────────────────────────────────────────────────┐    │
│  │      Parent Companion App (React Native / Flutter)      │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │    │
│  │  │  Dashboard   │  │ Real-time    │  │  Content     │ │    │
│  │  │  Analytics   │  │  Monitor     │  │  Control     │ │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │    │
│  └────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Data Flow Architecture

**Video Consumption Flow:**
1. Child opens app → Personalized feed loads from cache/API
2. AI recommends next videos based on profile + behavior
3. Video streams from CloudFront CDN (adaptive bitrate)
4. Engagement data sent to AWS IoT Core in real-time
5. Parent app receives live updates via WebSocket

**Personalization Flow:**
1. Parent creates child profile with attributes
2. Amazon Personalize trains recommendation model
3. Behavioral challenges tagged to content categories
4. Real-time viewing patterns update recommendations
5. Spaced repetition algorithm schedules reinforcement

**Device Sync Flow:**
1. Parent app generates QR code with pairing token
2. Child app scans QR → AWS IoT Core establishes connection
3. Real-time events stream bidirectionally
4. Offline actions queued and synced when online
5. Parent can remotely control child app (pause, skip)


## 3. Component Design

### 3.1 Child App (Mobile - React Native/Flutter)

**Purpose:** Immersive, distraction-free video consumption for children

**Key Features:**
- Full-screen vertical video player (9:16 aspect ratio)
- Reels-style swipe navigation (up/down)
- Minimal UI (no settings, no profile access)
- Offline mode with smart pre-downloads
- Voice command support
- Interactive tap elements

**Technology Stack:**
- **Framework:** React Native or Flutter (cross-platform)
- **Video Player:** react-native-video / video_player (Flutter)
- **Gesture Handling:** react-native-gesture-handler
- **Offline Storage:** AsyncStorage / SQLite
- **Voice Recognition:** AWS Transcribe SDK
- **Analytics:** AWS Amplify Analytics

**UI/UX Design Principles:**
- Zero text (icon-based navigation only)
- Large touch targets (min 44x44 dp)
- Haptic feedback for interactions
- Smooth 60fps animations
- Auto-play with seamless transitions
- Accidental tap prevention (swipe-only navigation)

**State Management:**
```typescript
interface ChildAppState {
  currentVideo: Video;
  videoQueue: Video[];
  offlineVideos: Video[];
  favorites: string[];
  watchHistory: WatchEvent[];
  syncStatus: 'online' | 'offline' | 'syncing';
}
```

### 3.2 Parent Companion App (Mobile - React Native/Flutter)

**Purpose:** Comprehensive monitoring, control, and analytics dashboard

**Key Features:**
- Real-time activity monitor
- Multi-child profile management
- Behavioral analytics dashboard
- Content filtering and approval
- Screen time management
- Remote control (pause, skip, stop)
- Behavior reporting interface
- Campaign enrollment

**Technology Stack:**
- **Framework:** React Native or Flutter
- **Charts:** react-native-chart-kit / fl_chart
- **Real-time:** AWS IoT Core SDK / WebSocket
- **State Management:** Redux / Provider
- **Authentication:** AWS Amplify Auth
- **Push Notifications:** Firebase Cloud Messaging

**Dashboard Sections:**
1. **Home:** Quick stats, current activity, alerts
2. **Monitor:** Real-time viewing, remote control
3. **Analytics:** Charts, trends, insights
4. **Profiles:** Child management, settings
5. **Content:** Library, filtering, playlists
6. **Reports:** Behavior logging, recommendations

**State Management:**
```typescript
interface ParentAppState {
  parentAccount: ParentAccount;
  children: ChildProfile[];
  activeChild: string;
  liveActivity: LiveActivity | null;
  analytics: AnalyticsSummary;
  notifications: Notification[];
  contentFilters: ContentFilter[];
}
```

### 3.3 Backend API Layer (AWS Lambda + API Gateway)

**Architecture:** Serverless microservices on AWS Lambda

**Core Services:**

**1. Authentication Service**
- Endpoints: `/auth/register`, `/auth/login`, `/auth/refresh`
- AWS Cognito integration
- JWT token management
- MFA support
- Biometric authentication flow

**2. Profile Service**
- Endpoints: `/profiles`, `/profiles/:id`, `/profiles/:id/challenges`
- Child profile CRUD operations
- Behavioral challenge management
- Interest and preference storage
- Avatar management

**3. Video Service**
- Endpoints: `/videos`, `/videos/:id`, `/videos/feed`
- Video metadata management
- Personalization layer application
- Content filtering by age/category
- Favorite and playlist management

**4. Recommendation Service**
- Endpoints: `/recommendations/:childId`
- Amazon Personalize integration
- Real-time feed generation
- Behavioral targeting
- Spaced repetition scheduling

**5. Analytics Service**
- Endpoints: `/analytics/:childId`, `/analytics/:childId/behavior`
- Engagement metrics calculation
- Behavioral trend analysis
- Progress tracking
- Report generation

**6. Sync Service**
- Endpoints: `/sync/pair`, `/sync/status`, `/sync/control`
- Device pairing via QR code
- AWS IoT Core integration
- Real-time event streaming
- Remote control commands

**7. Campaign Service**
- Endpoints: `/campaigns`, `/campaigns/:id/enroll`
- Monthly campaign management
- Progress tracking
- Badge and certificate generation
- Notification scheduling

**API Design Pattern:**
```typescript
// RESTful API with consistent response format
interface APIResponse<T> {
  success: boolean;
  data?: T;
  error?: {
    code: string;
    message: string;
  };
  metadata?: {
    timestamp: string;
    requestId: string;
  };
}
```

### 3.4 AI/ML Personalization Engine (AWS Services)

**Amazon Personalize Integration:**

**Dataset Groups:**
1. **Users Dataset:** Child profiles with attributes
2. **Items Dataset:** Video metadata with features
3. **Interactions Dataset:** Watch events, favorites, completions

**Recommendation Recipes:**
- **User-Personalization:** Primary feed generation
- **Similar-Items:** "Watch Next" suggestions
- **Personalized-Ranking:** Re-rank videos by relevance

**Real-time Personalization:**
```python
# Pseudo-code for recommendation flow
def get_personalized_feed(child_id: str, context: dict) -> List[Video]:
    # Get base recommendations from Amazon Personalize
    recommendations = personalize.get_recommendations(
        campaign_arn=CAMPAIGN_ARN,
        user_id=child_id,
        context={
            'time_of_day': context['time_of_day'],
            'day_of_week': context['day_of_week'],
            'behavioral_challenges': context['challenges']
        }
    )
    
    # Apply behavioral targeting filters
    filtered = apply_behavioral_filters(
        recommendations,
        child_profile.challenges
    )
    
    # Apply spaced repetition algorithm
    reinforced = apply_spaced_repetition(
        filtered,
        child_profile.watch_history
    )
    
    # Apply parent content filters
    approved = apply_parent_filters(
        reinforced,
        parent_settings.content_filters
    )
    
    return approved[:20]  # Return top 20 videos
```

**AWS SageMaker Behavioral Prediction:**

**Model:** Predict behavioral improvement likelihood

**Features:**
- Watch time per category
- Completion rates
- Favorite patterns
- Parent-reported incidents
- Campaign participation
- Time since last reinforcement

**Output:** Probability of improvement in each behavioral area

**Use Case:** Recommend optimal content timing and frequency


## 4. Data Models

### 4.1 Core Entities

**Parent Account**
```typescript
interface ParentAccount {
  id: string;                    // UUID
  email: string;                 // Unique
  phoneNumber?: string;
  passwordHash: string;          // Bcrypt
  name: string;
  createdAt: Date;
  lastLoginAt: Date;
  subscriptionTier: 'free' | 'premium';
  preferences: {
    language: string;
    notifications: boolean;
    emailAlerts: boolean;
  };
}
```

**Child Profile**
```typescript
interface ChildProfile {
  id: string;                    // UUID
  parentId: string;              // FK to ParentAccount
  name: string;
  age: number;                   // 3-8
  dateOfBirth: Date;
  gender: 'male' | 'female' | 'other';
  avatarUrl?: string;
  interests: string[];           // ['animals', 'sports', 'fantasy']
  culturalBackground: string;    // 'indian', 'regional'
  languagePreference: string;    // 'en', 'hi', 'ta'
  behavioralChallenges: BehaviorCategory[];
  createdAt: Date;
  updatedAt: Date;
}

enum BehaviorCategory {
  LISTENING = 'listening',
  SHARING = 'sharing',
  RESPECT = 'respect',
  MANNERS = 'manners',
  EMOTIONAL_REGULATION = 'emotional_regulation',
  KINDNESS = 'kindness',
  PATIENCE = 'patience',
  HONESTY = 'honesty',
  RESPONSIBILITY = 'responsibility',
  COOPERATION = 'cooperation'
}
```

**Video Content**
```typescript
interface Video {
  id: string;                    // UUID
  title: string;
  description: string;
  duration: number;              // seconds (30-90)
  category: BehaviorCategory;
  theme: 'adventure' | 'animals' | 'fantasy' | 'everyday' | 'sports' | 'cultural';
  ageGroup: '3-5' | '6-8';
  
  // Storage
  baseVideoUrl: string;          // S3 URL (template video)
  thumbnailUrl: string;
  
  // Personalization
  personalizationPoints: {
    nameInsertions: number[];    // Timestamp positions for name
    characterCustomization: boolean;
    culturalElements: string[];
  };
  
  // Metadata
  tags: string[];
  culturalContext: string[];     // ['diwali', 'holi', 'indian_family']
  moralValue: string;
  keywords: string[];
  
  // Quality
  resolutions: ['360p', '480p', '720p', '1080p'];
  
  createdAt: Date;
  version: number;
}
```

**Personalized Video Instance**
```typescript
interface PersonalizedVideo {
  id: string;
  childId: string;
  baseVideoId: string;
  
  // Personalization applied
  personalizedVideoUrl: string;  // CloudFront URL
  audioNarrationUrl: string;     // AWS Polly generated
  
  // Customizations
  childName: string;
  avatarStyle: string;
  culturalAdaptations: string[];
  languageCode: string;
  
  generatedAt: Date;
  expiresAt: Date;               // Cache expiry
}
```

**Watch Event**
```typescript
interface WatchEvent {
  id: string;
  childId: string;
  videoId: string;
  
  // Playback
  startedAt: Date;
  completedAt?: Date;
  durationWatched: number;       // seconds
  completionPercentage: number;  // 0-100
  
  // Engagement
  paused: boolean;
  pauseCount: number;
  replayed: boolean;
  favorited: boolean;
  interactionCount: number;      // taps on interactive elements
  
  // Context
  deviceType: 'tablet' | 'phone';
  networkType: '3g' | '4g' | '5g' | 'wifi';
  offline: boolean;
  
  // Sync
  syncedAt?: Date;
}
```

**Behavior Report**
```typescript
interface BehaviorReport {
  id: string;
  childId: string;
  parentId: string;
  
  date: Date;
  behaviorType: BehaviorCategory;
  
  // Incident details
  observation: string;           // Parent's description
  context: string;               // Where/when it happened
  sentiment: 'positive' | 'neutral' | 'negative';
  severity?: number;             // 1-5 (for negative behaviors)
  
  // AI recommendations
  recommendedVideos: string[];   // Video IDs
  recommendedActions: string[];
  
  createdAt: Date;
}
```

**Campaign**
```typescript
interface Campaign {
  id: string;
  name: string;                  // "Kindness Month"
  theme: string;
  description: string;
  
  startDate: Date;
  endDate: Date;
  
  dailyPrompts: DailyPrompt[];
  
  // Rewards
  badgeImageUrl: string;
  certificateTemplateUrl: string;
  
  // Targeting
  targetAgeGroup: '3-5' | '6-8' | 'all';
  behaviorCategory: BehaviorCategory;
  
  createdAt: Date;
}

interface DailyPrompt {
  day: number;                   // 1-30
  prompt: string;
  activitySuggestion: string;
  videoIds: string[];            // Recommended videos for the day
}
```

**Campaign Participation**
```typescript
interface CampaignParticipation {
  id: string;
  campaignId: string;
  childId: string;
  
  enrolledAt: Date;
  completedDays: number[];       // [1, 2, 3, 5, 7]
  currentStreak: number;
  longestStreak: number;
  
  completed: boolean;
  completedAt?: Date;
  
  // Rewards
  badgeEarnedAt?: Date;
  certificateUrl?: string;
}
```

**Device Pairing**
```typescript
interface DevicePairing {
  id: string;
  parentId: string;
  childId: string;
  
  parentDeviceId: string;
  childDeviceId: string;
  
  pairingToken: string;          // QR code payload
  iotTopicArn: string;           // AWS IoT Core topic
  
  status: 'active' | 'inactive' | 'expired';
  
  pairedAt: Date;
  lastSyncAt: Date;
  expiresAt: Date;
}
```

### 4.2 Database Schema Design

**DynamoDB Tables** (NoSQL - High throughput)

**Table: Users**
- Partition Key: `userId` (parent or child)
- Attributes: Profile data, preferences
- GSI: `email-index` for login

**Table: Videos**
- Partition Key: `videoId`
- Sort Key: `version`
- Attributes: Metadata, URLs, personalization config
- GSI: `category-age-index` for filtering

**Table: WatchEvents**
- Partition Key: `childId`
- Sort Key: `timestamp`
- Attributes: Engagement metrics
- GSI: `videoId-index` for video analytics
- TTL: 90 days (for GDPR compliance)

**Table: Recommendations**
- Partition Key: `childId`
- Sort Key: `timestamp`
- Attributes: Recommended video IDs, scores
- TTL: 24 hours (cache)

**RDS PostgreSQL** (Relational - Complex queries)

**Tables:**
- `parent_accounts`
- `child_profiles`
- `behavioral_challenges`
- `behavior_reports`
- `campaigns`
- `campaign_participations`
- `device_pairings`

**Relationships:**
- Parent 1:N Children
- Child N:M Campaigns
- Child 1:N BehaviorReports
- Child 1:1 DevicePairing


## 5. Video Personalization Pipeline

### 5.1 Template-Based Personalization (MVP)

**Video Template Structure:**
```
Base Video (MP4):
- Generic character (neutral appearance)
- Placeholder audio track
- Marker points for name insertion
- Cultural element placeholders

Personalization Layers:
1. Text Overlay: Child's name at key moments
2. Audio Narration: AWS Polly with child's name
3. Cultural Elements: Festival references, regional context
4. Avatar Matching: Character color/style based on child's avatar
```

**Personalization Workflow:**
```python
def personalize_video(base_video_id: str, child_profile: ChildProfile) -> PersonalizedVideo:
    # 1. Fetch base video template
    base_video = get_video_template(base_video_id)
    
    # 2. Generate personalized audio narration
    audio_url = generate_narration(
        script=base_video.script,
        child_name=child_profile.name,
        language=child_profile.languagePreference,
        voice_id=select_voice_for_age(child_profile.age)
    )
    
    # 3. Apply text overlays
    text_overlays = generate_text_overlays(
        child_name=child_profile.name,
        insertion_points=base_video.personalizationPoints.nameInsertions
    )
    
    # 4. Cultural adaptation
    cultural_elements = adapt_cultural_elements(
        base_elements=base_video.culturalContext,
        child_background=child_profile.culturalBackground
    )
    
    # 5. Composite video (server-side or pre-rendered)
    personalized_url = composite_video(
        base_video_url=base_video.baseVideoUrl,
        audio_url=audio_url,
        text_overlays=text_overlays,
        cultural_elements=cultural_elements
    )
    
    # 6. Upload to S3 and distribute via CloudFront
    cdn_url = upload_to_cdn(personalized_url)
    
    # 7. Cache for 7 days
    return PersonalizedVideo(
        childId=child_profile.id,
        baseVideoId=base_video_id,
        personalizedVideoUrl=cdn_url,
        audioNarrationUrl=audio_url,
        expiresAt=now() + timedelta(days=7)
    )
```

### 5.2 AWS Polly Voice Narration

**Voice Selection Strategy:**
```python
def select_voice_for_age(age: int, language: str) -> str:
    voice_map = {
        'en': {
            '3-5': 'Joanna',      # Warm, friendly female voice
            '6-8': 'Matthew'      # Clear, engaging male voice
        },
        'hi': {
            '3-5': 'Aditi',       # Hindi female voice
            '6-8': 'Aditi'
        }
    }
    age_group = '3-5' if age <= 5 else '6-8'
    return voice_map[language][age_group]

def generate_narration(script: str, child_name: str, language: str, voice_id: str) -> str:
    # Replace placeholders with child's name
    personalized_script = script.replace('{{childName}}', child_name)
    
    # Add SSML for natural speech
    ssml = f"""
    <speak>
        <prosody rate="90%" pitch="+5%">
            {personalized_script}
        </prosody>
        <break time="500ms"/>
        <prosody rate="80%">
            Great job, {child_name}!
        </prosody>
    </speak>
    """
    
    # Generate audio with AWS Polly
    response = polly_client.synthesize_speech(
        Text=ssml,
        TextType='ssml',
        OutputFormat='mp3',
        VoiceId=voice_id,
        LanguageCode=language
    )
    
    # Upload to S3
    audio_key = f"narrations/{uuid4()}.mp3"
    s3_client.put_object(
        Bucket=AUDIO_BUCKET,
        Key=audio_key,
        Body=response['AudioStream'].read(),
        ContentType='audio/mpeg'
    )
    
    return f"https://{CDN_DOMAIN}/{audio_key}"
```

### 5.3 Advanced AI Video Generation (Phase 2)

**Generative AI Pipeline (Future):**
1. **Script Generation:** GPT-4 creates custom story based on child profile
2. **Scene Generation:** Stable Diffusion creates personalized scenes
3. **Character Generation:** Child's face mapped to character (deepfake-lite)
4. **Animation:** AI-powered animation of generated scenes
5. **Voice Synthesis:** Cloned parent voice or professional narration
6. **Composition:** Automated video editing and rendering

**Technology Stack (Phase 2):**
- AWS SageMaker for model hosting
- Stable Diffusion for image generation
- D-ID or Synthesia for video generation
- ElevenLabs for voice cloning
- FFmpeg for video composition

## 6. Reels-Style Video Player Design

### 6.1 Player Architecture

**Component Structure:**
```typescript
interface ReelsPlayerProps {
  videoQueue: Video[];
  currentIndex: number;
  onSwipeUp: () => void;
  onSwipeDown: () => void;
  onVideoComplete: (event: WatchEvent) => void;
  offlineMode: boolean;
}

class ReelsPlayer extends Component<ReelsPlayerProps> {
  // Pre-load next 3 videos
  preloadVideos = () => {
    const nextVideos = this.props.videoQueue.slice(
      this.props.currentIndex + 1,
      this.props.currentIndex + 4
    );
    nextVideos.forEach(video => this.preloadVideo(video));
  };
  
  // Handle swipe gestures
  handleSwipe = (direction: 'up' | 'down') => {
    if (direction === 'up') {
      this.playNextVideo();
    } else {
      this.playPreviousVideo();
    }
  };
  
  // Track engagement
  trackEngagement = () => {
    const event: WatchEvent = {
      videoId: this.currentVideo.id,
      startedAt: this.playbackStartTime,
      durationWatched: this.getCurrentTime(),
      completionPercentage: this.getCompletionPercentage(),
      paused: this.pauseCount > 0,
      pauseCount: this.pauseCount,
      favorited: this.isFavorited,
      interactionCount: this.interactionCount
    };
    this.props.onVideoComplete(event);
  };
}
```

### 6.2 Gesture Handling

**Swipe Detection:**
```typescript
const swipeConfig = {
  velocityThreshold: 0.3,
  directionalOffsetThreshold: 80,
  gestureIsClickThreshold: 5
};

const onSwipeUp = () => {
  // Trigger next video with smooth transition
  Animated.timing(translateY, {
    toValue: -screenHeight,
    duration: 300,
    easing: Easing.out(Easing.cubic)
  }).start(() => {
    loadNextVideo();
  });
};

const onSwipeDown = () => {
  // Trigger previous video
  Animated.timing(translateY, {
    toValue: screenHeight,
    duration: 300,
    easing: Easing.out(Easing.cubic)
  }).start(() => {
    loadPreviousVideo();
  });
};
```

### 6.3 Adaptive Bitrate Streaming

**HLS/DASH Implementation:**
```typescript
const videoSource = {
  uri: video.personalizedVideoUrl,
  type: 'application/x-mpegURL',  // HLS
  headers: {
    'Authorization': `Bearer ${authToken}`
  }
};

const videoConfig = {
  // Adaptive bitrate
  automaticallyWaitsToMinimizeStalling: true,
  preferredForwardBufferDuration: 10,  // 10 seconds buffer
  
  // Quality selection
  maxBitRate: getMaxBitrate(networkType),
  
  // Offline support
  downloadable: true,
  downloadQuality: '720p'
};

function getMaxBitrate(networkType: string): number {
  const bitrateMap = {
    '5g': 5000000,   // 5 Mbps
    '4g': 2500000,   // 2.5 Mbps
    'wifi': 5000000,
    '3g': 1000000    // 1 Mbps
  };
  return bitrateMap[networkType] || 1000000;
}
```

### 6.4 Offline Mode Implementation

**Download Strategy:**
```typescript
class OfflineManager {
  // Smart download based on AI predictions
  async downloadRecommendedVideos(childId: string): Promise<void> {
    // Get next 20 recommended videos
    const recommendations = await getRecommendations(childId);
    
    // Filter by storage availability
    const availableStorage = await getAvailableStorage();
    const maxDownloads = Math.min(20, Math.floor(availableStorage / AVG_VIDEO_SIZE));
    
    // Download top videos
    const toDownload = recommendations.slice(0, maxDownloads);
    
    for (const video of toDownload) {
      await this.downloadVideo(video);
    }
  }
  
  // Auto-delete watched videos
  async cleanupWatchedVideos(): Promise<void> {
    const watchedVideos = await getWatchedVideos();
    const oldVideos = watchedVideos.filter(v => 
      v.watchedAt < Date.now() - 7 * 24 * 60 * 60 * 1000  // 7 days
    );
    
    for (const video of oldVideos) {
      await this.deleteVideo(video.id);
    }
  }
  
  // Sync when online
  async syncOfflineData(): Promise<void> {
    const pendingEvents = await getUnsyncedWatchEvents();
    
    for (const event of pendingEvents) {
      await uploadWatchEvent(event);
      await markAsSynced(event.id);
    }
  }
}
```


## 7. Real-Time Device Synchronization

### 7.1 AWS IoT Core Integration

**Device Pairing Flow:**
```typescript
// Parent App: Generate pairing QR code
async function generatePairingCode(parentId: string, childId: string): Promise<string> {
  // Create IoT thing for child device
  const thingName = `child-device-${childId}`;
  await iotClient.createThing({ thingName });
  
  // Generate pairing token
  const pairingToken = jwt.sign(
    { parentId, childId, thingName },
    SECRET_KEY,
    { expiresIn: '5m' }
  );
  
  // Create IoT topic for real-time communication
  const topicArn = `sanskar/${parentId}/${childId}`;
  
  // Store pairing in database
  await createDevicePairing({
    parentId,
    childId,
    pairingToken,
    iotTopicArn: topicArn,
    expiresAt: Date.now() + 5 * 60 * 1000
  });
  
  // Return QR code payload
  return JSON.stringify({
    token: pairingToken,
    topic: topicArn,
    endpoint: IOT_ENDPOINT
  });
}

// Child App: Scan and pair
async function pairDevice(qrPayload: string): Promise<void> {
  const { token, topic, endpoint } = JSON.parse(qrPayload);
  
  // Verify token
  const decoded = jwt.verify(token, SECRET_KEY);
  
  // Connect to AWS IoT Core
  const mqttClient = new AWSIoTMQTT({
    endpoint,
    clientId: `child-${decoded.childId}`,
    region: AWS_REGION
  });
  
  await mqttClient.connect();
  
  // Subscribe to parent commands
  await mqttClient.subscribe(`${topic}/commands`);
  
  // Publish device ready event
  await mqttClient.publish(`${topic}/events`, {
    type: 'device_paired',
    childId: decoded.childId,
    timestamp: Date.now()
  });
  
  // Store connection details
  await saveIoTConnection(decoded.childId, topic);
}
```

### 7.2 Real-Time Event Streaming

**Event Types:**
```typescript
// Child → Parent events
interface ChildEvent {
  type: 'video_started' | 'video_completed' | 'video_paused' | 
        'video_favorited' | 'interaction' | 'app_opened' | 'app_closed';
  childId: string;
  videoId?: string;
  timestamp: number;
  metadata?: any;
}

// Parent → Child commands
interface ParentCommand {
  type: 'pause' | 'resume' | 'skip' | 'stop' | 'update_filters' | 'sync_settings';
  parentId: string;
  childId: string;
  timestamp: number;
  payload?: any;
}
```

**Event Publishing (Child App):**
```typescript
class EventPublisher {
  private mqttClient: AWSIoTMQTT;
  private topic: string;
  
  async publishVideoStarted(videoId: string): Promise<void> {
    const event: ChildEvent = {
      type: 'video_started',
      childId: this.childId,
      videoId,
      timestamp: Date.now()
    };
    
    await this.mqttClient.publish(`${this.topic}/events`, event);
    
    // Also store locally for offline sync
    await storeEventLocally(event);
  }
  
  async publishVideoCompleted(videoId: string, watchEvent: WatchEvent): Promise<void> {
    const event: ChildEvent = {
      type: 'video_completed',
      childId: this.childId,
      videoId,
      timestamp: Date.now(),
      metadata: watchEvent
    };
    
    await this.mqttClient.publish(`${this.topic}/events`, event);
  }
}
```

**Command Handling (Child App):**
```typescript
class CommandHandler {
  private mqttClient: AWSIoTMQTT;
  
  async initialize(): Promise<void> {
    // Subscribe to parent commands
    await this.mqttClient.subscribe(`${this.topic}/commands`, (message) => {
      const command: ParentCommand = JSON.parse(message);
      this.handleCommand(command);
    });
  }
  
  private async handleCommand(command: ParentCommand): Promise<void> {
    switch (command.type) {
      case 'pause':
        await this.videoPlayer.pause();
        break;
      
      case 'resume':
        await this.videoPlayer.resume();
        break;
      
      case 'skip':
        await this.videoPlayer.skipToNext();
        break;
      
      case 'stop':
        await this.videoPlayer.stop();
        await this.navigateToHome();
        break;
      
      case 'update_filters':
        await this.updateContentFilters(command.payload);
        break;
      
      case 'sync_settings':
        await this.syncSettings();
        break;
    }
  }
}
```

### 7.3 Parent Dashboard Real-Time Updates

**WebSocket Connection (Parent App):**
```typescript
class RealtimeMonitor {
  private ws: WebSocket;
  
  async connect(parentId: string, childId: string): Promise<void> {
    const wsUrl = `wss://${API_DOMAIN}/realtime?parentId=${parentId}&childId=${childId}`;
    
    this.ws = new WebSocket(wsUrl);
    
    this.ws.onmessage = (event) => {
      const childEvent: ChildEvent = JSON.parse(event.data);
      this.handleChildEvent(childEvent);
    };
    
    this.ws.onerror = (error) => {
      console.error('WebSocket error:', error);
      this.reconnect();
    };
  }
  
  private handleChildEvent(event: ChildEvent): void {
    switch (event.type) {
      case 'video_started':
        this.updateCurrentVideo(event.videoId);
        this.showNotification(`${childName} started watching: ${videoTitle}`);
        break;
      
      case 'video_completed':
        this.updateAnalytics(event.metadata);
        this.incrementWatchCount();
        break;
      
      case 'video_favorited':
        this.addToFavorites(event.videoId);
        break;
      
      case 'app_opened':
        this.updateStatus('active');
        break;
      
      case 'app_closed':
        this.updateStatus('inactive');
        break;
    }
  }
  
  async sendCommand(command: ParentCommand): Promise<void> {
    // Publish command via IoT Core
    await iotClient.publish({
      topic: `${this.topic}/commands`,
      payload: JSON.stringify(command)
    });
  }
}
```

## 8. Content Delivery & CDN Strategy

### 8.1 AWS CloudFront Configuration

**Distribution Setup:**
```yaml
CloudFront Distribution:
  Origins:
    - S3 Bucket: sanskar-videos-prod
      OriginPath: /videos
      OriginAccessIdentity: Enabled
  
  Behaviors:
    - PathPattern: /videos/*
      ViewerProtocolPolicy: redirect-to-https
      AllowedMethods: [GET, HEAD, OPTIONS]
      CachedMethods: [GET, HEAD]
      Compress: true
      
  Cache Policy:
    MinTTL: 86400        # 1 day
    MaxTTL: 31536000     # 1 year
    DefaultTTL: 604800   # 7 days
    
  Geographic Restrictions:
    RestrictionType: whitelist
    Locations: [IN]      # India only (MVP)
    
  Price Class: PriceClass_200  # India, Asia, Europe
```

**Signed URLs for Security:**
```python
def generate_signed_url(video_id: str, child_id: str) -> str:
    # Verify child has access to this video
    if not has_access(child_id, video_id):
        raise PermissionError("Child does not have access to this video")
    
    # Generate CloudFront signed URL (expires in 24 hours)
    cloudfront_signer = CloudFrontSigner(KEY_PAIR_ID, rsa_signer)
    
    url = f"https://{CDN_DOMAIN}/videos/{video_id}.m3u8"
    
    signed_url = cloudfront_signer.generate_presigned_url(
        url,
        date_less_than=datetime.now() + timedelta(hours=24)
    )
    
    return signed_url
```

### 8.2 Video Encoding Pipeline

**AWS MediaConvert Job:**
```json
{
  "Role": "arn:aws:iam::ACCOUNT:role/MediaConvertRole",
  "Settings": {
    "Inputs": [{
      "FileInput": "s3://sanskar-raw-videos/input.mp4",
      "VideoSelector": {},
      "AudioSelectors": {
        "Audio Selector 1": {
          "DefaultSelection": "DEFAULT"
        }
      }
    }],
    "OutputGroups": [{
      "Name": "HLS",
      "OutputGroupSettings": {
        "Type": "HLS_GROUP_SETTINGS",
        "HlsGroupSettings": {
          "Destination": "s3://sanskar-videos-prod/",
          "SegmentLength": 6,
          "MinSegmentLength": 0
        }
      },
      "Outputs": [
        {
          "NameModifier": "_360p",
          "VideoDescription": {
            "Width": 360,
            "Height": 640,
            "CodecSettings": {
              "Codec": "H_264",
              "H264Settings": {
                "Bitrate": 800000,
                "RateControlMode": "CBR"
              }
            }
          }
        },
        {
          "NameModifier": "_720p",
          "VideoDescription": {
            "Width": 720,
            "Height": 1280,
            "CodecSettings": {
              "Codec": "H_264",
              "H264Settings": {
                "Bitrate": 2500000,
                "RateControlMode": "CBR"
              }
            }
          }
        }
      ]
    }]
  }
}
```

### 8.3 Intelligent Pre-Loading Strategy

**Predictive Pre-Loading:**
```typescript
class PreloadManager {
  private preloadQueue: Video[] = [];
  
  async updatePreloadQueue(childId: string, currentVideoId: string): Promise<void> {
    // Get AI predictions for next likely videos
    const predictions = await getNextVideoPredictions(childId, currentVideoId);
    
    // Sort by probability
    const sortedPredictions = predictions.sort((a, b) => b.probability - a.probability);
    
    // Pre-load top 3 videos
    this.preloadQueue = sortedPredictions.slice(0, 3).map(p => p.video);
    
    // Start pre-loading
    for (const video of this.preloadQueue) {
      await this.preloadVideo(video);
    }
  }
  
  private async preloadVideo(video: Video): Promise<void> {
    // Check if already cached
    if (await this.isCached(video.id)) {
      return;
    }
    
    // Pre-load first 10 seconds of video
    const preloadUrl = `${video.personalizedVideoUrl}#t=0,10`;
    
    await fetch(preloadUrl, {
      method: 'GET',
      headers: {
        'Range': 'bytes=0-1048576'  // First 1MB
      }
    });
    
    // Mark as pre-loaded
    await this.markPreloaded(video.id);
  }
}
```


## 9. Analytics & Behavioral Tracking

### 9.1 Engagement Analytics Pipeline

**Data Collection Flow:**
```
Child App → AWS IoT Core → Amazon Kinesis → Lambda → DynamoDB/RDS
                                ↓
                         Amazon QuickSight (Dashboards)
```

**Kinesis Stream Processing:**
```python
def process_watch_event(event: WatchEvent):
    # Real-time aggregation
    update_daily_stats(event.childId, {
        'total_watch_time': event.durationWatched,
        'videos_watched': 1,
        'completion_rate': event.completionPercentage
    })
    
    # Update recommendation model
    send_to_personalize(event)
    
    # Behavioral analysis
    analyze_behavioral_progress(event)
    
    # Parent notifications
    if should_notify_parent(event):
        send_parent_notification(event)
```

### 9.2 Behavioral Improvement Tracking

**Progress Calculation:**
```typescript
interface BehavioralProgress {
  category: BehaviorCategory;
  initialSeverity: number;      // 1-10 (parent-reported)
  currentSeverity: number;       // 1-10 (calculated)
  improvementPercentage: number;
  videosWatched: number;
  daysActive: number;
  trend: 'improving' | 'stable' | 'regressing';
  confidence: number;            // 0-1 (ML model confidence)
}

async function calculateBehavioralProgress(
  childId: string,
  category: BehaviorCategory
): Promise<BehavioralProgress> {
  // Get historical data
  const reports = await getBehaviorReports(childId, category);
  const watchEvents = await getCategoryWatchEvents(childId, category);
  
  // Calculate initial severity (from first reports)
  const initialReports = reports.slice(0, 5);
  const initialSeverity = average(initialReports.map(r => r.severity));
  
  // Calculate current severity (from recent reports)
  const recentReports = reports.slice(-5);
  const currentSeverity = average(recentReports.map(r => r.severity));
  
  // Calculate improvement
  const improvement = ((initialSeverity - currentSeverity) / initialSeverity) * 100;
  
  // Determine trend
  const trend = determineTrend(reports);
  
  // ML model prediction
  const prediction = await predictBehavioralOutcome(childId, category);
  
  return {
    category,
    initialSeverity,
    currentSeverity,
    improvementPercentage: improvement,
    videosWatched: watchEvents.length,
    daysActive: calculateActiveDays(watchEvents),
    trend,
    confidence: prediction.confidence
  };
}
```

### 9.3 Parent Dashboard Analytics

**Dashboard Widgets:**

**1. Real-Time Activity Widget**
```typescript
interface LiveActivity {
  status: 'watching' | 'idle' | 'offline';
  currentVideo?: {
    id: string;
    title: string;
    category: BehaviorCategory;
    progress: number;  // 0-100
  };
  sessionStartTime?: Date;
  videosWatchedToday: number;
  screenTimeToday: number;  // minutes
}
```

**2. Weekly Summary Widget**
```typescript
interface WeeklySummary {
  totalWatchTime: number;        // minutes
  videosWatched: number;
  averageSessionDuration: number;
  completionRate: number;        // percentage
  favoriteCategories: {
    category: BehaviorCategory;
    count: number;
  }[];
  streakDays: number;
  badges Earned: number;
}
```

**3. Behavioral Progress Widget**
```typescript
interface ProgressWidget {
  challenges: {
    category: BehaviorCategory;
    progress: number;            // 0-100
    trend: 'up' | 'down' | 'stable';
    lastUpdate: Date;
  }[];
  recentIncidents: BehaviorReport[];
  recommendations: string[];
}
```

**4. Content Insights Widget**
```typescript
interface ContentInsights {
  mostWatchedVideos: {
    videoId: string;
    title: string;
    watchCount: number;
  }[];
  favoriteThemes: string[];
  engagementByTimeOfDay: {
    hour: number;
    avgEngagement: number;
  }[];
}
```

## 10. Security & Privacy

### 10.1 Authentication & Authorization

**AWS Cognito User Pools:**
```typescript
// Parent registration
async function registerParent(email: string, password: string, name: string) {
  const params = {
    ClientId: COGNITO_CLIENT_ID,
    Username: email,
    Password: password,
    UserAttributes: [
      { Name: 'email', Value: email },
      { Name: 'name', Value: name },
      { Name: 'custom:role', Value: 'parent' }
    ]
  };
  
  const result = await cognito.signUp(params);
  
  // Send verification email
  await sendVerificationEmail(email);
  
  return result;
}

// JWT token validation
async function validateToken(token: string): Promise<ParentAccount> {
  const decoded = jwt.verify(token, COGNITO_PUBLIC_KEY);
  
  // Check token expiry
  if (decoded.exp < Date.now() / 1000) {
    throw new Error('Token expired');
  }
  
  // Fetch user from database
  const user = await getParentAccount(decoded.sub);
  
  return user;
}
```

**Role-Based Access Control:**
```typescript
enum Permission {
  VIEW_CHILD_PROFILE = 'view:child:profile',
  EDIT_CHILD_PROFILE = 'edit:child:profile',
  VIEW_ANALYTICS = 'view:analytics',
  CONTROL_PLAYBACK = 'control:playback',
  MANAGE_CONTENT = 'manage:content',
  VIEW_REPORTS = 'view:reports'
}

function checkPermission(user: ParentAccount, permission: Permission, childId: string): boolean {
  // Verify parent owns this child
  if (!user.childIds.includes(childId)) {
    return false;
  }
  
  // Check subscription tier permissions
  const tierPermissions = getTierPermissions(user.subscriptionTier);
  
  return tierPermissions.includes(permission);
}
```

### 10.2 Data Encryption

**Encryption at Rest:**
```yaml
S3 Bucket Encryption:
  Type: AES-256
  KMS Key: arn:aws:kms:region:account:key/key-id
  
DynamoDB Encryption:
  Type: AWS-managed KMS
  
RDS Encryption:
  Type: AES-256
  KMS Key: arn:aws:kms:region:account:key/key-id
```

**Encryption in Transit:**
```typescript
// All API calls use HTTPS
const apiClient = axios.create({
  baseURL: 'https://api.sanskar.app',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  },
  httpsAgent: new https.Agent({
    rejectUnauthorized: true,
    minVersion: 'TLSv1.2'
  })
});
```

### 10.3 Child Data Protection (COPPA Compliance)

**Data Minimization:**
```typescript
// Only collect essential data
interface ChildDataCollection {
  // Allowed
  name: string;
  age: number;
  interests: string[];
  watchHistory: WatchEvent[];
  
  // NOT collected
  // - Email address
  // - Phone number
  // - Precise location
  // - Biometric data
  // - Social media profiles
}
```

**Parental Consent:**
```typescript
async function createChildProfile(parentId: string, childData: ChildProfile): Promise<void> {
  // Verify parent consent
  const parent = await getParentAccount(parentId);
  
  if (!parent.consentGiven) {
    throw new Error('Parental consent required');
  }
  
  // Log consent
  await logConsent({
    parentId,
    childId: childData.id,
    consentType: 'data_collection',
    timestamp: Date.now(),
    ipAddress: getClientIP()
  });
  
  // Create profile
  await saveChildProfile(childData);
}
```

**Data Retention Policy:**
```typescript
// Auto-delete old data
async function enforceRetentionPolicy(): Promise<void> {
  // Delete watch events older than 90 days
  await deleteOldWatchEvents(90);
  
  // Delete inactive child profiles after 1 year
  await deleteInactiveProfiles(365);
  
  // Anonymize deleted user data
  await anonymizeDeletedUsers();
}
```

### 10.4 Content Moderation

**AWS Rekognition Integration:**
```python
def moderate_video_content(video_url: str) -> bool:
    # Analyze video for inappropriate content
    response = rekognition.start_content_moderation(
        Video={'S3Object': {'Bucket': BUCKET, 'Name': video_key}},
        MinConfidence=90.0
    )
    
    job_id = response['JobId']
    
    # Wait for analysis to complete
    result = wait_for_moderation_job(job_id)
    
    # Check for inappropriate content
    inappropriate_labels = [
        'Violence', 'Explicit Nudity', 'Suggestive', 
        'Drugs', 'Tobacco', 'Alcohol', 'Gambling'
    ]
    
    for label in result['ModerationLabels']:
        if label['ModerationLabel']['Name'] in inappropriate_labels:
            if label['Confidence'] > 90:
                return False  # Reject video
    
    return True  # Approve video
```

## 11. Scalability & Performance

### 11.1 Auto-Scaling Configuration

**ECS Fargate Auto-Scaling:**
```yaml
Service: sanskar-api
  DesiredCount: 2
  MinCapacity: 2
  MaxCapacity: 50
  
  ScalingPolicies:
    - Type: TargetTrackingScaling
      TargetValue: 70
      PredefinedMetricType: ECSServiceAverageCPUUtilization
      ScaleInCooldown: 300
      ScaleOutCooldown: 60
    
    - Type: TargetTrackingScaling
      TargetValue: 70
      PredefinedMetricType: ECSServiceAverageMemoryUtilization
```

**Lambda Concurrency:**
```yaml
Functions:
  VideoPersonalization:
    ReservedConcurrency: 100
    ProvisionedConcurrency: 10
  
  RecommendationEngine:
    ReservedConcurrency: 50
    ProvisionedConcurrency: 5
  
  AnalyticsProcessor:
    ReservedConcurrency: 200
```

### 11.2 Caching Strategy

**Multi-Layer Caching:**
```
Layer 1: CloudFront (Edge Cache) - 7 days
Layer 2: Redis (Application Cache) - 1 hour
Layer 3: DynamoDB DAX (Database Cache) - 5 minutes
```

**Redis Cache Implementation:**
```typescript
class CacheManager {
  private redis: Redis;
  
  async getRecommendations(childId: string): Promise<Video[]> {
    const cacheKey = `recommendations:${childId}`;
    
    // Try cache first
    const cached = await this.redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }
    
    // Fetch from API
    const recommendations = await fetchRecommendations(childId);
    
    // Cache for 1 hour
    await this.redis.setex(cacheKey, 3600, JSON.stringify(recommendations));
    
    return recommendations;
  }
  
  async invalidateCache(childId: string): Promise<void> {
    const patterns = [
      `recommendations:${childId}`,
      `profile:${childId}`,
      `analytics:${childId}:*`
    ];
    
    for (const pattern of patterns) {
      const keys = await this.redis.keys(pattern);
      if (keys.length > 0) {
        await this.redis.del(...keys);
      }
    }
  }
}
```

### 11.3 Database Optimization

**DynamoDB Optimization:**
```typescript
// Use batch operations
async function batchGetVideos(videoIds: string[]): Promise<Video[]> {
  const batches = chunk(videoIds, 100);  // DynamoDB limit
  
  const results = await Promise.all(
    batches.map(batch => 
      dynamodb.batchGet({
        RequestItems: {
          'Videos': {
            Keys: batch.map(id => ({ videoId: id }))
          }
        }
      })
    )
  );
  
  return results.flatMap(r => r.Responses.Videos);
}

// Use GSI for efficient queries
async function getVideosByCategory(category: BehaviorCategory, ageGroup: string): Promise<Video[]> {
  return await dynamodb.query({
    TableName: 'Videos',
    IndexName: 'category-age-index',
    KeyConditionExpression: 'category = :cat AND ageGroup = :age',
    ExpressionAttributeValues: {
      ':cat': category,
      ':age': ageGroup
    }
  });
}
```

**RDS Connection Pooling:**
```typescript
const pool = new Pool({
  host: RDS_ENDPOINT,
  database: 'sanskar',
  user: DB_USER,
  password: DB_PASSWORD,
  max: 20,              // Maximum connections
  min: 5,               // Minimum connections
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});
```


## 12. Monitoring & Observability

### 12.1 CloudWatch Metrics

**Custom Metrics:**
```typescript
// Video playback metrics
await cloudwatch.putMetricData({
  Namespace: 'Sanskar/VideoPlayback',
  MetricData: [
    {
      MetricName: 'VideoStartTime',
      Value: startTime,
      Unit: 'Milliseconds',
      Dimensions: [
        { Name: 'VideoId', Value: videoId },
        { Name: 'DeviceType', Value: deviceType }
      ]
    },
    {
      MetricName: 'BufferingRate',
      Value: bufferingPercentage,
      Unit: 'Percent'
    },
    {
      MetricName: 'CompletionRate',
      Value: completionRate,
      Unit: 'Percent'
    }
  ]
});

// User engagement metrics
await cloudwatch.putMetricData({
  Namespace: 'Sanskar/Engagement',
  MetricData: [
    {
      MetricName: 'DailyActiveUsers',
      Value: dauCount,
      Unit: 'Count'
    },
    {
      MetricName: 'AverageSessionDuration',
      Value: avgDuration,
      Unit: 'Seconds'
    },
    {
      MetricName: 'VideosPerSession',
      Value: avgVideos,
      Unit: 'Count'
    }
  ]
});
```

### 12.2 Distributed Tracing (AWS X-Ray)

**Lambda Function Tracing:**
```typescript
import AWSXRay from 'aws-xray-sdk-core';
const AWS = AWSXRay.captureAWS(require('aws-sdk'));

export async function handler(event: APIGatewayEvent): Promise<APIGatewayResponse> {
  const segment = AWSXRay.getSegment();
  
  // Create subsegment for recommendation logic
  const subsegment = segment.addNewSubsegment('GetRecommendations');
  
  try {
    const childId = event.pathParameters.childId;
    
    // Trace Personalize call
    subsegment.addAnnotation('childId', childId);
    const recommendations = await getRecommendations(childId);
    
    subsegment.addMetadata('recommendationCount', recommendations.length);
    subsegment.close();
    
    return {
      statusCode: 200,
      body: JSON.stringify(recommendations)
    };
  } catch (error) {
    subsegment.addError(error);
    subsegment.close();
    throw error;
  }
}
```

### 12.3 Logging Strategy

**Structured Logging:**
```typescript
interface LogEntry {
  timestamp: string;
  level: 'DEBUG' | 'INFO' | 'WARN' | 'ERROR';
  service: string;
  traceId: string;
  userId?: string;
  message: string;
  metadata?: any;
}

class Logger {
  log(level: string, message: string, metadata?: any): void {
    const entry: LogEntry = {
      timestamp: new Date().toISOString(),
      level: level as any,
      service: SERVICE_NAME,
      traceId: getTraceId(),
      userId: getCurrentUserId(),
      message,
      metadata
    };
    
    console.log(JSON.stringify(entry));
    
    // Send to CloudWatch Logs
    if (level === 'ERROR') {
      this.sendToCloudWatch(entry);
    }
  }
}

// Usage
logger.info('Video personalization started', {
  videoId: video.id,
  childId: child.id,
  duration: video.duration
});

logger.error('Video personalization failed', {
  videoId: video.id,
  error: error.message,
  stack: error.stack
});
```

### 12.4 Alerting

**CloudWatch Alarms:**
```yaml
Alarms:
  HighErrorRate:
    MetricName: Errors
    Namespace: AWS/Lambda
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    Threshold: 10
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SNSTopic
  
  HighLatency:
    MetricName: Duration
    Namespace: AWS/Lambda
    Statistic: Average
    Period: 60
    EvaluationPeriods: 3
    Threshold: 3000
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SNSTopic
  
  LowVideoStartTime:
    MetricName: VideoStartTime
    Namespace: Sanskar/VideoPlayback
    Statistic: Average
    Period: 300
    EvaluationPeriods: 2
    Threshold: 2000
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SNSTopic
```

## 13. Deployment Architecture

### 13.1 Infrastructure as Code (AWS CDK)

**CDK Stack Structure:**
```typescript
export class SanskarStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    
    // VPC
    const vpc = new ec2.Vpc(this, 'SanskarVPC', {
      maxAzs: 2,
      natGateways: 1
    });
    
    // S3 Buckets
    const videoBucket = new s3.Bucket(this, 'VideoBucket', {
      encryption: s3.BucketEncryption.KMS,
      versioned: true,
      lifecycleRules: [
        {
          expiration: cdk.Duration.days(90),
          transitions: [
            {
              storageClass: s3.StorageClass.INTELLIGENT_TIERING,
              transitionAfter: cdk.Duration.days(30)
            }
          ]
        }
      ]
    });
    
    // CloudFront Distribution
    const distribution = new cloudfront.Distribution(this, 'CDN', {
      defaultBehavior: {
        origin: new origins.S3Origin(videoBucket),
        viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
        cachePolicy: cloudfront.CachePolicy.CACHING_OPTIMIZED
      },
      priceClass: cloudfront.PriceClass.PRICE_CLASS_200
    });
    
    // DynamoDB Tables
    const videosTable = new dynamodb.Table(this, 'Videos', {
      partitionKey: { name: 'videoId', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'version', type: dynamodb.AttributeType.NUMBER },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
      encryption: dynamodb.TableEncryption.AWS_MANAGED,
      pointInTimeRecovery: true
    });
    
    // Lambda Functions
    const recommendationFunction = new lambda.Function(this, 'RecommendationFunction', {
      runtime: lambda.Runtime.NODEJS_18_X,
      handler: 'index.handler',
      code: lambda.Code.fromAsset('lambda/recommendation'),
      environment: {
        VIDEOS_TABLE: videosTable.tableName,
        PERSONALIZE_CAMPAIGN_ARN: personalizeArn
      },
      timeout: cdk.Duration.seconds(30),
      memorySize: 1024
    });
    
    // API Gateway
    const api = new apigateway.RestApi(this, 'SanskarAPI', {
      restApiName: 'Sanskar API',
      deployOptions: {
        stageName: 'prod',
        tracingEnabled: true,
        loggingLevel: apigateway.MethodLoggingLevel.INFO
      }
    });
    
    // Cognito User Pool
    const userPool = new cognito.UserPool(this, 'UserPool', {
      selfSignUpEnabled: true,
      signInAliases: { email: true },
      autoVerify: { email: true },
      passwordPolicy: {
        minLength: 8,
        requireLowercase: true,
        requireUppercase: true,
        requireDigits: true,
        requireSymbols: true
      },
      mfa: cognito.Mfa.OPTIONAL
    });
  }
}
```

### 13.2 CI/CD Pipeline

**GitHub Actions Workflow:**
```yaml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm test
      - run: npm run lint
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-south-1
      
      - name: Deploy CDK Stack
        run: |
          npm ci
          npm run build
          npx cdk deploy --require-approval never
      
      - name: Deploy Lambda Functions
        run: |
          cd lambda
          npm ci
          npm run build
          aws lambda update-function-code \
            --function-name sanskar-recommendation \
            --zip-file fileb://dist/recommendation.zip
```

### 13.3 Environment Configuration

**Multi-Environment Setup:**
```typescript
// config/environments.ts
export const environments = {
  dev: {
    apiEndpoint: 'https://dev-api.sanskar.app',
    cdnDomain: 'dev-cdn.sanskar.app',
    iotEndpoint: 'dev-iot.ap-south-1.amazonaws.com',
    cognitoUserPoolId: 'ap-south-1_DEV123',
    personalizeArn: 'arn:aws:personalize:ap-south-1:ACCOUNT:campaign/dev-campaign'
  },
  staging: {
    apiEndpoint: 'https://staging-api.sanskar.app',
    cdnDomain: 'staging-cdn.sanskar.app',
    iotEndpoint: 'staging-iot.ap-south-1.amazonaws.com',
    cognitoUserPoolId: 'ap-south-1_STG123',
    personalizeArn: 'arn:aws:personalize:ap-south-1:ACCOUNT:campaign/staging-campaign'
  },
  prod: {
    apiEndpoint: 'https://api.sanskar.app',
    cdnDomain: 'cdn.sanskar.app',
    iotEndpoint: 'iot.ap-south-1.amazonaws.com',
    cognitoUserPoolId: 'ap-south-1_PROD123',
    personalizeArn: 'arn:aws:personalize:ap-south-1:ACCOUNT:campaign/prod-campaign'
  }
};
```

## 14. Cost Optimization

### 14.1 AWS Cost Breakdown (Estimated Monthly - 10K Users)

```
Service                    Cost/Month
----------------------------------------
S3 Storage (1TB)          $23
CloudFront (1TB transfer) $85
Lambda (10M invocations)  $20
DynamoDB (On-demand)      $50
RDS (db.t3.medium)        $60
Cognito (10K MAU)         $27.50
IoT Core (10M messages)   $8
Personalize               $150
Polly (1M characters)     $4
Rekognition               $10
SageMaker (inference)     $100
----------------------------------------
Total:                    ~$537.50/month
```

### 14.2 Cost Optimization Strategies

**1. S3 Intelligent Tiering:**
```typescript
// Automatically move infrequently accessed videos to cheaper storage
const lifecycleRule = {
  id: 'IntelligentTiering',
  status: 'Enabled',
  transitions: [
    {
      days: 30,
      storageClass: 'INTELLIGENT_TIERING'
    },
    {
      days: 90,
      storageClass: 'GLACIER'
    }
  ]
};
```

**2. Lambda Reserved Concurrency:**
```typescript
// Reserve capacity for predictable workloads
const reservedConcurrency = {
  functionName: 'sanskar-recommendation',
  reservedConcurrentExecutions: 10  // Saves ~30% vs on-demand
};
```

**3. DynamoDB Auto-Scaling:**
```yaml
AutoScaling:
  MinCapacity: 5
  MaxCapacity: 100
  TargetUtilization: 70
  ScaleInCooldown: 60
  ScaleOutCooldown: 60
```

**4. CloudFront Cost Optimization:**
```typescript
// Use Price Class 200 (India, Asia, Europe only)
const priceClass = cloudfront.PriceClass.PRICE_CLASS_200;  // Saves 25% vs global

// Enable compression
const compress = true;  // Reduces bandwidth by 70%
```

## 15. Testing Strategy

### 15.1 Unit Testing

**Jest Configuration:**
```typescript
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};

// Example test
describe('RecommendationService', () => {
  it('should return personalized recommendations', async () => {
    const childId = 'child-123';
    const recommendations = await getRecommendations(childId);
    
    expect(recommendations).toHaveLength(20);
    expect(recommendations[0]).toHaveProperty('videoId');
    expect(recommendations[0]).toHaveProperty('score');
  });
  
  it('should filter by behavioral challenges', async () => {
    const childId = 'child-123';
    const challenges = [BehaviorCategory.SHARING];
    
    const recommendations = await getRecommendations(childId, { challenges });
    
    recommendations.forEach(rec => {
      expect(rec.category).toBe(BehaviorCategory.SHARING);
    });
  });
});
```

### 15.2 Integration Testing

**API Integration Tests:**
```typescript
describe('Video API', () => {
  let authToken: string;
  
  beforeAll(async () => {
    authToken = await getTestAuthToken();
  });
  
  it('should get personalized video feed', async () => {
    const response = await request(app)
      .get('/api/videos/feed')
      .set('Authorization', `Bearer ${authToken}`)
      .query({ childId: 'child-123' });
    
    expect(response.status).toBe(200);
    expect(response.body.data).toBeInstanceOf(Array);
    expect(response.body.data.length).toBeGreaterThan(0);
  });
  
  it('should track watch event', async () => {
    const watchEvent = {
      videoId: 'video-123',
      durationWatched: 45,
      completionPercentage: 75
    };
    
    const response = await request(app)
      .post('/api/analytics/watch-event')
      .set('Authorization', `Bearer ${authToken}`)
      .send(watchEvent);
    
    expect(response.status).toBe(201);
  });
});
```

### 15.3 End-to-End Testing

**Playwright E2E Tests:**
```typescript
import { test, expect } from '@playwright/test';

test.describe('Child App Flow', () => {
  test('should play video and swipe to next', async ({ page }) => {
    await page.goto('https://child-app.sanskar.app');
    
    // Wait for video to load
    await page.waitForSelector('video');
    
    // Verify video is playing
    const video = await page.$('video');
    const isPlaying = await video.evaluate((v: HTMLVideoElement) => !v.paused);
    expect(isPlaying).toBe(true);
    
    // Swipe up to next video
    await page.touchscreen.swipe({ x: 200, y: 600 }, { x: 200, y: 100 });
    
    // Verify new video loaded
    await page.waitForTimeout(1000);
    const newVideoSrc = await video.getAttribute('src');
    expect(newVideoSrc).not.toBe(previousVideoSrc);
  });
});

test.describe('Parent App Flow', () => {
  test('should monitor child activity in real-time', async ({ page }) => {
    await page.goto('https://parent-app.sanskar.app');
    
    // Login
    await page.fill('[name="email"]', 'parent@test.com');
    await page.fill('[name="password"]', 'Test123!');
    await page.click('button[type="submit"]');
    
    // Navigate to monitor
    await page.click('text=Monitor');
    
    // Verify live activity widget
    await expect(page.locator('.live-activity')).toBeVisible();
    await expect(page.locator('.current-video-title')).toContainText('');
  });
});
```

### 15.4 Load Testing

**Artillery Load Test:**
```yaml
config:
  target: 'https://api.sanskar.app'
  phases:
    - duration: 60
      arrivalRate: 10
      name: Warm up
    - duration: 300
      arrivalRate: 50
      name: Sustained load
    - duration: 120
      arrivalRate: 100
      name: Peak load
  
scenarios:
  - name: Get Recommendations
    flow:
      - post:
          url: '/auth/login'
          json:
            email: '{{ $randomEmail() }}'
            password: 'Test123!'
          capture:
            - json: '$.token'
              as: 'authToken'
      
      - get:
          url: '/videos/feed'
          headers:
            Authorization: 'Bearer {{ authToken }}'
          expect:
            - statusCode: 200
            - contentType: json
```

## 16. Future Enhancements

### 16.1 Phase 2 Features (Months 4-6)

**1. Generative AI Video Creation**
- AWS SageMaker for custom video generation models
- Real-time video personalization with child's face
- Dynamic storyline adaptation based on engagement

**2. Advanced Analytics**
- Predictive behavioral modeling
- Personalized parenting recommendations
- Comparative analytics (child vs. age group)

**3. Multi-Language Support**
- 5+ Indian regional languages
- Automatic language detection
- Cultural context adaptation per language

### 16.2 Phase 3 Features (Months 7-12)

**1. School Integration (B2B)**
- Classroom dashboard for teachers
- Group behavioral goals
- School-wide campaigns
- Parent-teacher communication

**2. Parent Community**
- Forums and discussion boards
- Expert Q&A sessions
- Parenting tips and resources
- Success story sharing

**3. Wearable Integration**
- Smartwatch app for children
- Real-time behavior tracking
- Gentle reminders and prompts
- Achievement notifications

### 16.3 Long-Term Vision

**1. Global Expansion**
- Adapt to other countries and cultures
- Multi-currency support
- Localized content libraries
- Regional partnerships

**2. AI Behavioral Coach**
- Personalized parenting guidance
- Real-time intervention suggestions
- Behavioral pattern analysis
- Expert consultation booking

**3. Marketplace**
- Third-party content creators
- Premium content subscriptions
- Custom video commissions
- Educational partnerships

---

**Document Version:** 2.0  
**Last Updated:** [Date]  
**Status:** Draft for AI for Bharat Competition  
**Owner:** Sanskar Engineering Team  
**Reviewers:** Product, Security, AWS Solutions Architect
