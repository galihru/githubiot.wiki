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