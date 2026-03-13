# Sensors Wave HarmonyOS SDK

[Sensors Wave](http://sensorswave.com/) HarmonyOS SDK is a data analytics tracking library for HarmonyOS applications, supporting API 10+ (HarmonyOS 4.0+) with Stage model architecture.

If you're new to Sensors Wave, check out our product and create an account at [sensorswave.com](http://sensorswave.com/).

## Requirements

- **DevEco Studio**: 4.0+
- **HarmonyOS API**: 10+ (HarmonyOS 4.0+)
- **Language**: ArkTS
- **Application Model**: Stage Model

## SDK Usage

### 1. Install SDK

Install the SDK via OHPM:

```bash
ohpm install @sensorswave/harmony-sdk
```

Or add the dependency in your project's `oh-package.json5`:

```json5
{
  "dependencies": {
    "@sensorswave/harmony-sdk": "^latest"
  }
}
```

### 2. Configure Permissions

Add necessary permissions in `src/main/module.json5`:

```json5
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.INTERNET",
        "reason": "$string:internet_permission_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "always"
        }
      },
      {
        "name": "ohos.permission.GET_NETWORK_INFO",
        "reason": "$string:network_info_permission_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "always"
        }
      },
      {
        "name": "ohos.permission.GET_WIFI_INFO",
        "reason": "$string:wifi_info_permission_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "always"
        }
      }
    ]
  }
}
```

**Permission Description:**
- `ohos.permission.INTERNET` - Required permission, allows the application to access the network
- `ohos.permission.GET_NETWORK_INFO` - Required permission, allows the application to get network information
- `ohos.permission.GET_WIFI_INFO` - Optional permission, allows the application to get WiFi information

### 3. Initialize SDK

Initialize SDK in the `onCreate` method of `UIAbility`:

```typescript
import UIAbility from '@ohos.app.ability.UIAbility';
import { Sensorswave } from '@sensorswave/harmony-sdk';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    // Initialize SDK (synchronous, returns immediately)
    // SDK will initialize in background automatically
    Sensorswave.getInstance().init('your-source-token', {
      apiHost: 'https://your-api-host.com',
      context: this.context,
      debug: false,
      autoCapture: true
    });
  }
}
```

**Important:** All SDK methods (except A/B testing) are now **synchronous** and return immediately. Events are queued and sent in the background automatically.

### 4. Auto Tracking

When `autoCapture: true` (default), the SDK automatically initializes UIObserver in the background and enables automatic tracking of app and page lifecycle events, including `$AppStart`, `$AppEnd`, `$AppPageView`, and `$AppPageLeave`.

**No manual registration required** - the SDK automatically sets up all listeners during initialization.

```typescript
export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    // Initialize SDK
    Sensorswave.getInstance().init('your-source-token', {
      context: this.context,
      autoCapture: true  // Enable auto tracking
    });
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    windowStage.loadContent('pages/Index', (err) => {
      // Load page content
    });
  }
}
```

### 5. Navigation Methods Supported by Auto Tracking

The SDK uses UIObserver to listen for page navigation events and automatically triggers `$AppPageView` and `$AppPageLeave`.

**Supported Navigation Methods:**

| Navigation Method | Support | Description | Example |
|------------------|---------|-------------|---------|
| **Router** | ✅ Fully Supported | Traditional Router navigation | `router.pushUrl()` |
| **Navigation** | ✅ Fully Supported | HarmonyOS Navigation component | `NavDestination` |
| **Component State** | ❌ Not Supported | Page switching via `@State` variable | Conditional rendering |

#### Router Navigation Example

```typescript
import router from '@ohos.router';

// Navigate to page
router.pushUrl({
  url: 'pages/DetailPage',
  params: { id: '123' }
});

// Go back
router.back();
```

#### Navigation Component Example

```typescript
import { Navigation, NavPathStack } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  private navStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.navStack) {
      // Page content
    }
    .navDestination((name: string, params: ESObject) => {
      // NavDestination page
    })
  }
}
```

**Note:** If you use component state navigation (e.g., `@State currentPage` for page switching), the SDK **cannot** automatically trigger page view events. We recommend using Router or Navigation components for fully automatic page tracking.

### 6. Send Custom Events

```typescript
import { Sensorswave, PropertyStore } from '@sensorswave/harmony-sdk';

// Send custom event (trackEvent) - synchronous call
const props = new PropertyStore();
props.set('buttonName', 'submit');
props.set('page', 'home');
props.set('category', 'user_action');
Sensorswave.getInstance().trackEvent('button_click', props);
```

```typescript
import { Sensorswave, PropertyStore } from '@sensorswave/harmony-sdk';

// Advanced custom event (track) - synchronous call
const advancedProps = new PropertyStore();
advancedProps.set('product_id', '12345');

Sensorswave.getInstance().track({
  event: 'product_view',
  properties: advancedProps,
  time: Date.now(),
  trace_id: 'custom-trace-id'
});
```

---

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| sourceToken | string | *required* | Data ingestion token |
| apiHost | string | *required* | Data ingestion server URL |
| context | Context | *required* | Application context (for app info collection) |
| debug | boolean | false | Enable debug mode |
| autoCapture | boolean | true | Auto-track preset events (lifecycle events) |
| enableClickTrack | boolean | false | Enable automatic click tracking |
| batchSend | boolean | true | Enable batch sending |
| enableAB | boolean | false | Enable A/B testing |
| abRefreshInterval | number | 600000 | A/B test config refresh interval (milliseconds) |

---

## API Methods

### Event Tracking

Examples in this section use:
`import { Sensorswave, PropertyStore } from '@sensorswave/harmony-sdk';`

**Note:** All tracking methods are **synchronous** and return immediately. Events are queued and sent in the background.

#### trackEvent

Send a custom event with additional properties.

**Parameters:**
- `event` (string, required): Event name
- `properties` (PropertyStore, optional): Event properties

**Returns:** void (synchronous)

**Example:**
```typescript
const props = new PropertyStore();
props.set('product_id', '12345');
props.set('product_name', 'Wireless Earbuds');
props.set('category', 'Electronics');
props.set('price', 299.00);
Sensorswave.getInstance().trackEvent('product_view', props);
```

#### track

Send a fully customized event payload.

**Parameters:**
- `eventData` (SensorswaveSendEvent, required): Full event payload

**Returns:** void (synchronous)

**Example:**
```typescript
const props = new PropertyStore();
props.set('source', 'manual');
Sensorswave.getInstance().track({
  event: 'custom_event',
  properties: props,
  time: Date.now(),
  trace_id: 'custom-trace-id'
});
```

### User Profile

All user profile methods are **synchronous** and return immediately. Properties are queued and sent in the background.

#### profileSet

Set user properties. If a property already exists, it will be overwritten.

**Parameters:**
- `properties` (PropertyStore, required): User properties to set

**Returns:** void (synchronous)

**Example:**
```typescript
const props = new PropertyStore();
props.set('name', 'John Doe');
props.set('age', 30);
props.set('plan', 'premium');
Sensorswave.getInstance().profileSet(props);
```

#### profileSetOnce

Set user properties only if they don't already exist. Existing properties will not be overwritten.

**Parameters:**
- `properties` (PropertyStore, required): User properties to set once

**Returns:** void (synchronous)

**Example:**
```typescript
const props = new PropertyStore();
props.set('signup_date', '2024-01-15');
props.set('initial_referrer', 'google');
props.set('initial_campaign', 'spring_sale');
Sensorswave.getInstance().profileSetOnce(props);
```

#### profileIncrement

Increment numeric user properties by a specified amount.

**Parameters:**
- `properties` (PropertyStore, required): Numeric properties to increment

**Returns:** void (synchronous)

**Example:**
```typescript
const props = new PropertyStore();
props.set('login_count', 1);
props.set('points_earned', 100);
props.set('purchases_count', 1);
Sensorswave.getInstance().profileIncrement(props);
```

#### profileAppend

Append new values to list-type user properties without deduplication.

**Parameters:**
- `properties` (PropertyStore, required): Properties with array values to append

**Returns:** void (synchronous)

**Example:**
```typescript
const props = new PropertyStore();
props.set('categories_viewed', ['electronics', 'mobile_phones']);
props.set('tags', ['new_customer', 'q1_2024']);
Sensorswave.getInstance().profileAppend(props);
```

#### profileUnion

Append new values to list-type user properties with deduplication.

**Parameters:**
- `properties` (PropertyStore, required): Properties with array values to append with deduplication

**Returns:** void (synchronous)

**Example:**
```typescript
const props = new PropertyStore();
props.set('interests', ['technology', 'gaming']);
props.set('newsletter_subscriptions', ['tech_news']);
Sensorswave.getInstance().profileUnion(props);
```

#### profileUnset

Set specific user properties to null (effectively removing them).

**Parameters:**
- `properties` (string | string[], required): Property name(s) to unset

**Returns:** void (synchronous)

**Example:**
```typescript
// Unset single property
Sensorswave.getInstance().profileUnset('temporary_campaign');

// Unset multiple properties
Sensorswave.getInstance().profileUnset(['old_plan', 'expired_flag', 'temp_id']);
```

#### profileDelete

Delete all user profile data for the current user. This operation cannot be undone.

**Returns:** void (synchronous)

**Example:**
```typescript
Sensorswave.getInstance().profileDelete();
```

### User Identity

All user identity methods are **synchronous**.

#### identify

Set the login ID for the current user and send a binding event to associate anonymous behavior with the identified user.

**Parameters:**
- `loginId` (string, required): Unique identifier for the user (e.g., email, user ID, username)

**Returns:** void (synchronous)

**Example:**
```typescript
Sensorswave.getInstance().identify('user_12345');
```

#### setLoginId

Set the login ID for the current user without sending a binding event.

**Parameters:**
- `loginId` (string, required): Unique identifier for the user

**Returns:** void (synchronous)

**Example:**
```typescript
Sensorswave.getInstance().setLoginId('user_12345');
```

#### getAnonId

Get the anonymous user ID.

**Returns:** string (synchronous)

**Example:**
```typescript
const anonId = Sensorswave.getInstance().getAnonId();
```

#### getLoginId

Get the logged-in user ID.

**Returns:** string (synchronous)

**Example:**
```typescript
const loginId = Sensorswave.getInstance().getLoginId();
```

### Common Properties

All common properties methods are **synchronous**.

#### registerCommonProperties

Register common properties that will be included with all events.

**Parameters:**
- `properties` (CommonProps, required): Properties to register

**Returns:** void (synchronous)

**Example:**
```typescript
import { CommonProps } from '@sensorswave/harmony-sdk';

const commonProps = new CommonProps();
commonProps.set('app_version', '1.0.0');
commonProps.set('environment', 'production');
commonProps.set('user_tier', 'vip');
Sensorswave.getInstance().registerCommonProperties(commonProps);
```

#### clearCommonProperties

Remove specific registered common properties.

**Parameters:**
- `propertyNames` (string[], required): Array of property names to remove

**Returns:** void (synchronous)

**Example:**
```typescript
Sensorswave.getInstance().clearCommonProperties(['app_version', 'user_tier']);
```

### A/B Testing

**Note:** A/B testing methods are **asynchronous** and require network requests.

#### checkFeatureGate

Check if a feature gate (feature flag) is enabled for the current user.

**Parameters:**
- `key` (string, required): The feature gate key to check

**Returns:** Promise<boolean>

**Example:**
```typescript
// Check if a feature is enabled
const isEnabled = await Sensorswave.getInstance().checkFeatureGate('new_checkout_flow');
if (isEnabled) {
  // Show new feature
  showNewCheckout();
} else {
  // Show old feature
  showOldCheckout();
}
```

#### getExperiment

Get experiment variant data for the current user.

**Parameters:**
- `key` (string, required): The experiment key to retrieve

**Returns:** Promise<Record<string, Object>>

**Example:**
```typescript
const experiment = await Sensorswave.getInstance().getExperiment('homepage_layout');
if (experiment) {
  const { layout_type, color_scheme } = experiment;
  applyLayout(layout_type, color_scheme);
}
```

---

## Preset Events

SDK automatically captures the following preset events:

**Lifecycle Events** (when `autoCapture` is enabled):

| Event Name | Trigger | Exclusive Properties |
|------------|---------|---------------------|
| `$AppInstall` | First app launch | - |
| `$AppStart` | App enters foreground | `$screen_name` |
| `$AppEnd` | App enters background | `$screen_name`, `$event_duration` |
| `$AppPageView` | Page shown | `$screen_name`, `$title`, `$url` |
| `$AppPageLeave` | Page hidden | `$screen_name`, `$title`, `$url`, `$event_duration` |

**Click Event** (when `enableClickTrack` is enabled):

| Event Name | Trigger | Exclusive Properties |
|------------|---------|---------------------|
| `$AppClick` | Control clicked | `$screen_name`, `$element_type`, `$element_id`, `$element_content`, `$element_position`, `$element_selector` |

#### $AppClick Event Details

**Component Support:**

SDK uses UIObserver's `willClick` event to automatically capture component click events, using a **blacklist mechanism** to filter input components.

**Supported Component Types:**

- **Interaction Components**: Button, Toggle, Checkbox, Radio, Slider, Rating
- **Container Components**: Stack, Row, Column, Flex, Grid, List, Scroll
- **Media Components**: Image, Text, Span, ImageAnimator
- **Navigation Components**: Navigator, Tabs, Divider, Panel

> **Important Notes:**
> 1. All components that support click events will be automatically captured (including custom clickable containers)
> 2. For components like Dialog, Menu/Option, TabBar, the `$element_content` property may not be collected

**Enablement:**

```typescript
Sensorswave.getInstance().init('your-source-token', {
  context: this.context,
  enableClickTrack: true  // Enable click auto-tracking
});
```

**Note:** `enableClickTrack` defaults to `false` and must be explicitly enabled.

## Preset Properties

SDK automatically collects the following preset properties:

**SDK Related:**
- `$lib`: "harmony"
- `$lib_version`: SDK version

**Device Related:**
- `$manufacturer`: Device manufacturer
- `$model`: Device model
- `$os`: "HarmonyOS"
- `$os_version`: OS version
- `$screen_width`: Screen width
- `$screen_height`: Screen height

**App Specific:**
- `$network_type`: Network type (wifi, 4G, 5G, etc.)
- `$wifi`: Whether on WiFi
- `$app_version`: App version
- `$app_id`: App ID
- `$app_name`: App name
- `$brand`: Device brand

**Common:**
- `$timezone_offset`: Timezone offset
- `$language`: System language

---

## License

Apache-2.0
