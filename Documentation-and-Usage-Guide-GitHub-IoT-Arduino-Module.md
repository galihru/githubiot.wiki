# GitHub IoT Arduino Module Wiki

### Author by
1. GALIH RIDHO UTOMO
2. Fionita Fahra Azzahra

Welcome to the official wiki for the GitHub IoT Arduino Module. This wiki provides comprehensive documentation for using GitHub as a data storage backend for your IoT projects.

## Wiki Navigation

* **[Home](Home)**
* **[Installation Guide](Installation-Guide)**
* **[API Reference](API-Reference)**
* **[Usage Examples](Usage-Examples)**
* **[Technical Details](Technical-Details)**
* **[Performance Optimization](Performance-Optimization)**
* **[Troubleshooting](Troubleshooting)**
* **[Advanced Usage](Advanced-Usage)**
* **[Contributing](Contributing)**

---

# Home

## GitHub IoT Arduino Module

*Version 1.0.0 - February 24, 2025*

The `githubiot` library enables ESP8266 and ESP32 microcontrollers to use GitHub repositories as data storage backends for IoT applications. This approach leverages GitHub's infrastructure to provide a simple, accessible, and version-controlled data storage solution without the need for dedicated database servers.

### Key Features

- **GitHub Integration**: Store and retrieve sensor data directly in GitHub repositories
- **Version Control**: Automatic handling of GitHub's SHA-based versioning system
- **JSON Support**: Native handling of structured data through ArduinoJson
- **Cross-Platform**: Compatible with both ESP8266 and ESP32 platforms
- **Minimal Infrastructure**: No need for dedicated databases or servers
- **Secure Authentication**: Support for GitHub token-based authentication
- **Web Accessible**: Data can be viewed and managed through GitHub's web interface

### Quick Start

```cpp
#include <githubiot.h>

// Configuration
const char* token = "Bearer ghp_xxxxxxxxxxxxxxxxxxxx";
const char* repo_url = "https://api.github.com/repos/username/repo/contents/data.json";

// Initialize module
githubiot iot_module(token, repo_url);

void setup() {
  // Get current SHA
  String sha = iot_module.get_current_sha();
  
  // Create data
  DynamicJsonDocument doc(1024);
  doc["sensor"] = "temperature";
  doc["value"] = 25.5;
  
  // Upload to GitHub
  iot_module.upload_to_github(doc, sha);
}
```

### When to Use This Library

This library is ideal for:

- Projects that need data persistence without complex infrastructure
- Applications where occasional data updates are sufficient
- Systems where version history of data is valuable
- Educational and demonstration projects
- IoT deployments with limited update frequency requirements

For detailed information, visit the [Installation Guide](Installation-Guide) to get started.

### How to Integrated GitHub Action

This library can integrated in GitHub Action:

> [!IMPORTANT]
> Change your repository settings
- Go to your repository settings, then select the Action menu then select the General menu 
- After that select Read and write permissions The workflow has read and write permissions in the repository for all scopes in the Workflow permissions section.

> [!NOTE]
> Copy and paste the following snippet into your .yml file.

Copy and paste the following snippet into your .yml file. Detail by [IoT GitHub Marketplace](https://github.com/marketplace/actions/generate-iot-dashboard). You can see detail below

```yml
- name: Generate IoT Dashboard
  uses: 4211421036/iotgithub@v1.0.1
  with:
    json_filename: 'data.json'
    html_filename: 'index.html'
    css_filename: 'styles.css'
    site_title: 'My IoT Dashboard'
    chart_title: 'IoT Data Chart'
- name: Commit and push changes
  run: |
    git config --global user.name "GitHub Actions"
    git config --global user.email "actions@github.com"
    git add .
    if git commit -m "Auto-generated IoT dashboard files"; then
      git push
    else
      echo "No changes to commit."
    fi
```

---

# Installation-Guide

## Installation Guide

This page provides detailed instructions for installing and configuring the GitHub IoT Arduino Module.

### Prerequisites

Before installing the library, ensure you have:

1. **Arduino IDE** (1.8.x or later)
2. **ESP8266** or **ESP32** board support installed
3. **GitHub Account** with repository creation privileges
4. **Internet connectivity** for your IoT device

### Library Dependencies

The following libraries are required:

- **ArduinoJson** (v6.x or later)
- **base64** library
- WiFi and HTTPClient libraries (included in ESP core packages)

### Installation Methods

#### Method 1: Using the Arduino Library Manager

1. Open the Arduino IDE
2. Navigate to **Sketch > Include Library > Manage Libraries**
3. In the search box, type "githubiot"
4. Find the library in the list and click <mark style="background-color:blue;">INSTALL</mark>
5. Install any dependencies if prompted

#### Method 2: Manual Installation

1. Download the library ZIP file from the [GitHub repository](https://github.com/4211421036/githubiot/releases)
2. In the Arduino IDE, go to **Sketch > Include Library > Add .ZIP Library**
3. Select the downloaded ZIP file
4. Restart the Arduino IDE

### GitHub Repository Setup

1. Create a new repository on GitHub or use an existing one
2. Generate a Personal Access Token:
   - Go to GitHub **Settings > Developer settings > Personal access tokens**
   - Click **Generate new token**
   - Select the **repo** scope
   - Copy the generated token

### Library Configuration

In your Arduino sketch:

```cpp
#include <githubiot.h>

// GitHub configuration
const char* token = "Bearer ghp_your_token_here"; // Note the "Bearer " prefix
const char* repo_url = "https://api.github.com/repos/username/repo/contents/filename.json";

// Initialize the library
githubiot iot_module(token, repo_url);
```

### Verifying Installation

To verify that the library is correctly installed and configured:

1. Upload the following test sketch:

```cpp
#include <githubiot.h>

// WiFi credentials
const char* ssid = "your_wifi_ssid";
const char* password = "your_wifi_password";

// GitHub configuration
const char* token = "Bearer your_token";
const char* repo_url = "https://api.github.com/repos/username/repo/contents/test.json";

githubiot iot_module(token, repo_url);

void setup() {
  Serial.begin(115200);
  
  // Connect to WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("Connected to WiFi");
  
  // Test GitHub connection
  String sha = iot_module.get_current_sha();
  if (sha != "") {
    Serial.println("Successfully connected to GitHub!");
    Serial.println("Current SHA: " + sha);
  } else {
    Serial.println("Failed to connect to GitHub. Check your token and URL.");
  }
}

void loop() {
  // Nothing here
}
```

2. Open the Serial Monitor at 115200 baud
3. Verify that the connection is successful

For additional support, see the [Troubleshooting](Troubleshooting) page.

---

# API-Reference

## API Reference

This page documents all classes, methods, and properties available in the GitHub IoT Arduino Module.

### Class: `githubiot`

The main class for interacting with GitHub repositories for IoT data storage.

#### Constructor

```cpp
githubiot(const char* token, const char* repo_url)
```

Creates a new instance of the githubiot class.

**Parameters:**
- `token`: GitHub authentication token with 'Bearer ' prefix
- `repo_url`: GitHub API URL for the target file

**Example:**
```cpp
const char* token = "Bearer ghp_xxxxxxxxxxxxxxxxxxxx";
const char* repo_url = "https://api.github.com/repos/username/repo/contents/data.json";
githubiot iot_module(token, repo_url);
```

#### Method: `get_current_sha()`

```cpp
String get_current_sha()
```

Retrieves the current SHA hash of the file in the GitHub repository.

**Returns:**
- String containing the SHA hash, or empty string if failed

**Example:**
```cpp
String sha = iot_module.get_current_sha();
if (sha != "") {
  Serial.println("Current SHA: " + sha);
} else {
  Serial.println("Failed to get SHA");
}
```

#### Method: `upload_to_github()`

```cpp
void upload_to_github(DynamicJsonDocument doc, String& last_sha)
```

Uploads JSON data to GitHub by updating the specified file.

**Parameters:**
- `doc`: ArduinoJson DynamicJsonDocument containing the data to upload
- `last_sha`: Reference to the current SHA string (will be updated with new SHA)

**Example:**
```cpp
DynamicJsonDocument doc(1024);
doc["sensor"] = "temperature";
doc["value"] = 25.5;
doc["timestamp"] = 1645729845;

String sha = iot_module.get_current_sha();
iot_module.upload_to_github(doc, sha);
```

### Private Class Members

These members are used internally by the class:

```cpp
private:
    const char* _token;     // GitHub authentication token
    const char* _repo_url;  // GitHub repository API URL
    String _last_sha;       // Last known SHA hash
```

### Header File Structure

```cpp
#ifndef GITHUBIOT_H
#define GITHUBIOT_H

#include <Arduino.h>
#include <ArduinoJson.h>
#include <base64.h>

// Platform-specific includes
#ifdef ESP32
  #include <WiFi.h>
  #include <HTTPClient.h>
#elif defined(ESP8266)
  #include <ESP8266WiFi.h>
  #include <ESP8266HTTPClient.h>
#endif

class githubiot {
public:
    githubiot(const char* token, const char* repoUrl);
    String get_current_sha();
    void upload_to_github(DynamicJsonDocument doc, String& last_sha);
private:
    const char* _token;
    const char* _repo_url;
    String _last_sha;
};

#endif
```

For usage examples, see the [Usage Examples](Usage-Examples) page.

---

# Usage-Examples

## Usage Examples

This page provides practical examples of using the GitHub IoT Arduino Module for various IoT scenarios.

### Basic Data Logging

This example demonstrates how to log sensor data to GitHub at regular intervals.

```cpp
#include <githubiot.h>

// Configuration
const char* ssid = "WiFi_SSID";
const char* password = "WiFi_Password";
const char* token = "Bearer ghp_xxxxxxxxxxxxxxxxxxxx";
const char* repo_url = "https://api.github.com/repos/username/repo/contents/sensor_log.json";

// Initialize the module
githubiot iot_module(token, repo_url);

void setup() {
  Serial.begin(115200);
  
  // Connect to WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("Connected to WiFi");
}

void loop() {
  // Get sensor reading
  float temperature = 23.5; // Replace with actual sensor reading
  
  // Get current SHA
  String sha = iot_module.get_current_sha();
  
  // Create data document
  DynamicJsonDocument doc(1024);
  doc["device_id"] = "esp32_01";
  doc["sensor"] = "temperature";
  doc["value"] = temperature;
  doc["timestamp"] = millis();
  
  // Upload to GitHub
  iot_module.upload_to_github(doc, sha);
  Serial.println("Data uploaded");
  
  // Wait before next reading
  delay(60000); // Upload once per minute
}
```

### Multiple Sensor Data Collection

This example shows how to collect and upload data from multiple sensors.

```cpp
#include <githubiot.h>

// Configuration
const char* ssid = "WiFi_SSID";
const char* password = "WiFi_Password";
const char* token = "Bearer ghp_xxxxxxxxxxxxxxxxxxxx";
const char* repo_url = "https://api.github.com/repos/username/repo/contents/multi_sensor.json";

// Initialize the module
githubiot iot_module(token, repo_url);

void setup() {
  Serial.begin(115200);
  
  // Connect to WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("Connected to WiFi");
}

void loop() {
  // Read sensor values (replace with actual sensor readings)
  float temperature = 23.5;
  float humidity = 65.2;
  float pressure = 1013.25;
  
  // Get current SHA
  String sha = iot_module.get_current_sha();
  
  // Create data document
  DynamicJsonDocument doc(1024);
  JsonObject data = doc.createNestedObject("data");
  data["temperature"] = temperature;
  data["humidity"] = humidity;
  data["pressure"] = pressure;
  doc["timestamp"] = millis();
  
  // Upload to GitHub
  iot_module.upload_to_github(doc, sha);
  Serial.println("Data uploaded");
  
  // Wait before next reading
  delay(300000); // 5 minutes
}
```

### Time Series Data with Timestamp

This example uses NTP to get accurate timestamps for data logging.

```cpp
#include <githubiot.h>
#include <time.h>

// Configuration
const char* ssid = "WiFi_SSID";
const char* password = "WiFi_Password";
const char* token = "Bearer ghp_xxxxxxxxxxxxxxxxxxxx";
const char* repo_url = "https://api.github.com/repos/username/repo/contents/timeseries.json";
const char* ntpServer = "pool.ntp.org";
const long gmtOffset_sec = 0;
const int daylightOffset_sec = 3600;

// Initialize the module
githubiot iot_module(token, repo_url);

void setup() {
  Serial.begin(115200);
  
  // Connect to WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("Connected to WiFi");
  
  // Init and get the time
  configTime(gmtOffset_sec, daylightOffset_sec, ntpServer);
}

void loop() {
  // Get current time
  struct tm timeinfo;
  if(!getLocalTime(&timeinfo)){
    Serial.println("Failed to obtain time");
    return;
  }
  
  char timestamp[20];
  strftime(timestamp, 20, "%Y-%m-%d %H:%M:%S", &timeinfo);
  
  // Get sensor reading
  float temperature = 23.5; // Replace with actual sensor reading
  
  // Get current SHA
  String sha = iot_module.get_current_sha();
  
  // Create data document
  DynamicJsonDocument doc(1024);
  doc["timestamp"] = timestamp;
  doc["temperature"] = temperature;
  
  // Upload to GitHub
  iot_module.upload_to_github(doc, sha);
  Serial.println("Data uploaded at: " + String(timestamp));
  
  // Wait before next reading
  delay(3600000); // 1 hour
}
```

For more advanced usage patterns, see the [Advanced Usage](Advanced-Usage) page.

---

# Technical-Details

## Technical Details

This page explains the technical aspects of how the GitHub IoT Arduino Module works.

### GitHub API Interaction

#### API Workflow

The library interacts with GitHub's REST API through the following workflow:

1. **Authentication**: Each request includes a GitHub Personal Access Token
2. **GET Request**: Retrieves file metadata, including the SHA hash
3. **Content Processing**: Prepares and encodes new content
4. **PUT Request**: Updates the file with new content and the current SHA
5. **Response Handling**: Processes the API response, including the new SHA

#### GitHub Content API Endpoints

The library uses GitHub's Contents API endpoints:

- **GET** `/repos/:owner/:repo/contents/:path` - Get file contents
- **PUT** `/repos/:owner/:repo/contents/:path` - Update file contents

### Base64 Encoding

GitHub requires file contents to be Base64 encoded in API requests. The encoding process follows mathematical principles:

$$ \text{Base64}(M) = \text{concat}(B_1, B_2, \ldots, B_n) $$

Where each block $B_i$ is computed from 3 octets of the input message $M$:

$$ B_i = \text{enc}(M_{3i-2}, M_{3i-1}, M_{3i}) $$

For the last block, if the input length is not a multiple of 3, padding is applied:

$$ \text{padding} = \begin{cases}
  \text{''} & \text{if } |M| \equiv 0 \pmod{3} \\
  \text{'='} & \text{if } |M| \equiv 2 \pmod{3} \\
  \text{'=='} & \text{if } |M| \equiv 1 \pmod{3}
\end{cases} $$

### HTTP Headers and Status Codes

The library uses the following HTTP headers for API requests:

**For GET requests:**
```
Authorization: Bearer {token}
```

**For PUT requests:**
```
Authorization: Bearer {token}
Content-Type: application/json
```

The library handles various HTTP status codes:

| Status Code | Description | Library Action |
|-------------|-------------|----------------|
| 200 (OK) | Request successful | Process response |
| 401 (Unauthorized) | Invalid token | Return error |
| 404 (Not Found) | File or repo not found | Return error |
| 409 (Conflict) | SHA mismatch | Return error |
| 422 (Unprocessable Entity) | Validation failed | Return error |

### JSON Structure

The library uses ArduinoJson to handle JSON data. The JSON document structure is determined by the user, but the library handles the GitHub API-specific JSON structures.

**Example GitHub API PUT payload:**
```json
{
  "message": "Update data",
  "content": "eyJzZW5zb3IiOiJ0ZW1wZXJhdHVyZSIsInZhbHVlIjoyMy41fQ==",
  "sha": "f5f369a7a67a6c2c59daa9e10f65c22c17d9c643"
}
```

Where:
- `message`: Commit message
- `content`: Base64-encoded JSON data
- `sha`: Current file SHA hash

### Memory Considerations

The memory required for a JSON document can be estimated with:

$$ \text{requiredSize} \approx \text{jsonLength} \times 1.1 + 10 $$

For ESP8266 devices, the maximum document size is more constrained than on ESP32 devices.

For more information on performance optimization, see the [Performance Optimization](Performance-Optimization) page.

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

# Troubleshooting

## Troubleshooting

This page provides solutions for common issues encountered when using the GitHub IoT Arduino Module.

### Connection Issues

#### Failed to Connect to WiFi

**Symptoms:**
- Sketch hangs at WiFi connection
- Serial output shows repeated connection attempts

**Solutions:**
1. Verify WiFi credentials
2. Check signal strength
3. Implement connection timeout:

```cpp
WiFi.begin(ssid, password);
uint32_t connectionStart = millis();
while (WiFi.status() != WL_CONNECTED && millis() - connectionStart < 10000) {
  delay(100);
}

if (WiFi.status() != WL_CONNECTED) {
  Serial.println("WiFi connection failed. Check credentials or signal strength.");
  // Implement fallback behavior
}
```

#### Failed to Connect to GitHub API

**Symptoms:**
- `get_current_sha()` returns empty string
- No data appears in repository

**Solutions:**
1. Verify GitHub token has correct permissions
2. Check repository URL format
3. Ensure repository exists and is accessible
4. Verify internet connectivity

```cpp
// Test GitHub connection
String sha = iot_module.get_current_sha();
if (sha != "") {
  Serial.println("GitHub connection successful");
} else {
  Serial.println("GitHub connection failed. Check token and URL.");
  // Log HTTP status code if available
}
```

### Authentication Issues

#### HTTP 401 Unauthorized

**Symptoms:**
- `get_current_sha()` returns empty string
- Serial monitor may show HTTP 401 error

**Solutions:**
1. Ensure token is valid and has not expired
2. Check token has "repo" scope
3. Verify token format includes "Bearer " prefix

```cpp
// Correct format
const char* token = "Bearer ghp_xxxxxxxxxxxxxxxxxxxx";

// Incorrect format (missing "Bearer " prefix)
const char* token = "ghp_xxxxxxxxxxxxxxxxxxxx";
```

#### HTTP 404 Not Found

**Symptoms:**
- `get_current_sha()` returns empty string
- Serial monitor may show HTTP 404 error

**Solutions:**
1. Verify repository URL format
2. Check that repository exists
3. For new files, create the file manually first

```cpp
// Correct URL format
const char* repo_url = "https://api.github.com/repos/username/repo/contents/filename.json";

// Common error: missing 'contents' in path
const char* repo_url = "https://api.github.com/repos/username/repo/filename.json";
```

### Data Issues

#### JSON Parsing Errors

**Symptoms:**
- Upload fails
- ArduinoJson may show serialization warnings

**Solutions:**
1. Ensure JSON document size is adequate
2. Validate JSON structure
3. Add debug output:

```cpp
// Debug JSON serialization
String jsonOutput;
serializeJson(doc, jsonOutput);
Serial.println("JSON output: " + jsonOutput);
```

#### Base64 Encoding Issues

**Symptoms:**
- Upload fails with HTTP 422 error
- Corrupted data in GitHub

**Solutions:**
1. Verify base64 library is working correctly
2. Check payload construction

### Diagnostic Techniques

#### Enable Debug Output

Add this before including the library:

```cpp
#define DEBUG_GITHUBIOT
#include <githubiot.h>
```

#### HTTP Response Logging

Modify the library to log HTTP responses:

```cpp
int httpCode = http.GET();
String response = http.getString();
Serial.println("HTTP Code: " + String(httpCode));
Serial.println("Response: " + response);
```

#### Memory Debugging

Check for memory issues:

```cpp
Serial.print("Free Heap: ");
Serial.println(ESP.getFreeHeap());

DynamicJsonDocument doc(1024);
// ... populate document

Serial.print("Free Heap after JSON: ");
Serial.println(ESP.getFreeHeap());
```

For advanced usage and customization, see the [Advanced Usage](Advanced-Usage) page.

---

# Advanced-Usage

## Advanced Usage

This page covers advanced techniques and customizations for the GitHub IoT Arduino Module.

### Custom HTTP Methods

The standard library implements GET and PUT requests. You can extend it with additional methods:

```cpp
// Add to githubiot.h
public:
    String downloadFileContent();
    bool deleteFile(String& sha);

// Implement in githubiot.cpp
String githubiot::downloadFileContent() {
    HTTPClient http;
    String content = "";
    
    http.begin(_repo_url);
    http.addHeader("Authorization", _token);
    int httpCode = http.GET();
    
    if (httpCode == HTTP_CODE_OK) {
        DynamicJsonDocument doc(1024);
        deserializeJson(doc, http.getString());
        String b64content = doc["content"].as<String>();
        content = base64::decode(b64content);
    }
    
    http.end();
    return content;
}

bool githubiot::deleteFile(String& sha) {
    HTTPClient http;
    bool success = false;
    
    http.begin(_repo_url);
    http.addHeader("Content-Type", "application/json");
    http.addHeader("Authorization", _token);
    
    String payload = "{\"message\":\"Delete file\",\"sha\":\"" + sha + "\"}";
    int httpCode = http.sendRequest("DELETE", payload);
    
    success = (httpCode == HTTP_CODE_OK);
    http.end();
    return success;
}
```

### Custom Commit Messages

Modify the `upload_to_github` method to accept custom commit messages:

```cpp
// Update method signature in githubiot.h
void upload_to_github(DynamicJsonDocument doc, String& last_sha, String commitMessage = "Update data");

// Update implementation in githubiot.cpp
void githubiot::upload_to_github(DynamicJsonDocument doc, String& last_sha, String commitMessage) {
    // ... existing code ...
    
    String payload = "{\"message\":\"" + commitMessage + "\",\"content\":\"" + encodedData + "\",\"sha\":\"" + last_sha + "\"}";
    
    // ... rest of method ...
}
```

### Time Series Data Collection

This advanced example maintains a growing time series by downloading, parsing, and appending to existing data:

```cpp
void appendTimeSeriesData(float newValue) {
  // Get current SHA
  String sha = iot_module.get_current_sha();
  if (sha == "") {
    Serial.println("Failed to get SHA");
    return;
  }
  
  // Download current content
  String content = iot_module.downloadFileContent(); // Custom method
  
  // Parse existing data or create new document
  DynamicJsonDocument doc(4096); // Larger document for time series
  
  if (content.length() > 0) {
    DeserializationError error = deserializeJson(doc, content);
    if (error) {
      Serial.println("Failed to parse content");
      return;
    }
  } else {
    // Initialize new document
    doc.createNestedArray("data");
  }
  
  // Add new data point
  JsonObject newPoint = doc["data"].createNestedObject();
  newPoint["timestamp"] = getTimeStamp(); // Your time function
  newPoint["value"] = newValue;
  
  // Limit array size if needed
  const size_t MAX_POINTS = 100;
  while (doc["data"].size() > MAX_POINTS) {
    // Remove oldest entry (first element)
    JsonArray data = doc["data"];
    for (size_t i = 0; i < data.size() - 1; i++) {
      data[i] = data[i + 1];
    }
    data.remove(data.size() - 1);
  }
  
  // Upload updated document
  iot_module.upload_to_github(doc, sha, "Add data point");
}
```

