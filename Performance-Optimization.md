---

# Performance-Optimization

## Performance Optimization

This page provides guidance on optimizing your GitHub IoT implementation for better performance and efficiency.

### Memory Usage Optimization

#### JSON Document Sizing

The ArduinoJson library requires pre-allocation of memory. The optimal size can be calculated using:

$$ \text{optimalSize} = \text{JSON string length} \times 1.1 + 10 $$

For example, if your JSON string is ~200 bytes:

$$ \text{optimalSize} = 200 \times 1.1 + 10 = 230 \text{ bytes} $$

But it's recommended to allocate a bit more to accommodate variations:

```cpp
DynamicJsonDocument doc(256);  // Next power of 2 above 230
```

#### Memory-Efficient Patterns

```cpp
// AVOID: Creating unnecessarily large documents
DynamicJsonDocument doc(4096);  // Too large for simple data

// BETTER: Right-size your document
DynamicJsonDocument doc(256);  // Appropriate for simple data

// AVOID: String duplication
String sensorType = "temperature";
doc["sensor"] = sensorType;  // Creates a copy

// BETTER: Use string literals directly
doc["sensor"] = "temperature";  // No extra copy
```

### Network Performance

#### Rate Limits

GitHub API has rate limits that must be considered:
- Authenticated requests: 5,000 requests/hour

To avoid hitting these limits:

```cpp
// AVOID: Frequent updates without need
void loop() {
  uploadData();
  delay(10000);  // Updates every 10 seconds - too frequent
}

// BETTER: Space out your updates
void loop() {
  uploadData();
  delay(300000);  // Every 5 minutes is more reasonable
}
```

#### Error Backoff

Implement exponential backoff for error handling:

```cpp
int retryCount = 0;
bool success = false;

while (!success && retryCount < MAX_RETRIES) {
  String sha = iot_module.get_current_sha();
  if (sha != "") {
    iot_module.upload_to_github(doc, sha);
    success = true;
  } else {
    retryCount++;
    int backoffTime = 1000 * pow(2, retryCount);  // Exponential backoff
    delay(backoffTime);
  }
}
```

### Power Optimization

For battery-powered devices, power optimization is critical:

#### Deep Sleep Mode

```cpp
#include <githubiot.h>

// Sleep duration in microseconds (15 minutes = 15 * 60 * 1000000)
#define SLEEP_DURATION 900000000

void setup() {
  Serial.begin(115200);
  
  // Connect to WiFi and upload data
  // ...
  
  // Go to deep sleep
  Serial.println("Going to sleep...");
  ESP.deepSleep(SLEEP_DURATION);
}

void loop() {
  // This will not run as device is in deep sleep
}
```

#### Efficient WiFi Usage

```cpp
void setup() {
  // Initialize but don't connect yet
  WiFi.mode(WIFI_STA);
  WiFi.disconnect();
}

void uploadData() {
  // Connect only when needed
  WiFi.begin(ssid, password);
  
  // Set timeout for connection
  uint32_t connectionStart = millis();
  while (WiFi.status() != WL_CONNECTED && 
         millis() - connectionStart < 10000) {
    delay(100);
  }
  
  if (WiFi.status() == WL_CONNECTED) {
    // Upload data
    // ...
    
    // Disconnect when done
    WiFi.disconnect();
  }
}
```

### Computation Optimization

Optimize your code to minimize computation:

```cpp
// AVOID: Recalculating values repeatedly
void loop() {
  for (int i = 0; i < 10; i++) {
    float convertedValue = rawValue * 3.3 / 4096 * 100;
    // Use convertedValue
  }
}

// BETTER: Calculate once and reuse
void loop() {
  float convertedValue = rawValue * 3.3 / 4096 * 100;
  for (int i = 0; i < 10; i++) {
    // Use convertedValue
  }
}
```

For troubleshooting performance issues, see the [Troubleshooting](Troubleshooting) page.

---