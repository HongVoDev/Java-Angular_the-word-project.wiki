This wiki page guides you through setting up your IMDB Watsonx.ai account, obtaining the necessary API key, and configuring your Spring Boot application (specifically, the `EmotionAnalysisService`) to utilize the Watsonx.ai sentiment analysis capabilities.

### 1. Creating a Watsonx.ai Account (if you don't have one)

* **Navigate to the IBM Cloud:** Go to the [IBM Cloud website](https://cloud.ibm.com/).

* **Create an Account or Log In:** If you don't have an account, click "Create an IBMid" and follow the registration process. If you already have an account, log in.

### 2. Provisioning the Natural Language Understanding Service

1. **Access the Catalog:** Once logged in, navigate to the IBM Cloud catalog. You can usually find this through a "Catalog" link in the top navigation.

2. **Search for Natural Language Understanding:** In the catalog search bar, type "Natural Language Understanding" and select the service.

3. **Configure the Service:**
* **Choose a Plan:** Select a service plan (e.g., Lite, Standard, Premium). The "Lite" plan is often a good starting point for development and testing, as it's free but has usage limits.
* **Specify a Service Name:** Give your Natural Language Understanding instance a unique name (e.g., "my-nlu-service").
* **Select a Resource Group:** Choose the resource group where you want to provision the service. If you're unsure, use the default.
* **Location:** select the location where your project is held.

4. **Create the Service Instance:** Click the "Create" button. This will provision your Natural Language Understanding service instance.

### 3. Obtaining Your API Key and URL

1. **Navigate to Service Credentials:** After the service instance is created, you'll be redirected to its dashboard. In the left-hand navigation, look for and click on "Service credentials".

2. **View Credentials:** If there are no existing credentials, click "New credential". Otherwise, click "View credentials" on the existing credential.

3. **Copy the API Key and URL:** The credentials will be displayed in JSON format. You need two key pieces of information:

* `apikey`: This is your API key. Copy this value.
* `url`: This is the base URL for the Natural Language Understanding service. Copy this value. It will look similar to `https://api.us-east.natural-language-understanding.watson.cloud.ibm.com/instances/{your-instance-id}`

**Important:** Treat your API key like a password. Do not commit it directly to your code repository. Use environment variables or a secure configuration management system.

### 4. Configuring Your Spring Boot Application

1. Open [application.properties](https://github.com/HongVoDev/Java-Angular_the-word-project/blob/27cfef38d7aa1e0dfec5daf741507f9db4d4fcbf/backendJournal/src/main/resources/application.properties)

2. **Add the API Key and URL:** Update the values in the `application.properties` file, replacing the placeholders with the actual values you copied from the IBM Cloud:

```properties
ibm.watson.nlu.apikey=-------api key here----------
ibm.watson.nlu.url=--------url here----------
ibm.watson.nlu.version=2021-11-27
```

3. Integrate Watsonx.ai [WatsonConfig.java](https://github.com/HongVoDev/Java-Angular_the-word-project/blob/27cfef38d7aa1e0dfec5daf741507f9db4d4fcbf/backendJournal/src/main/java/com/journal/backendJournal/WatsonConfig.java)

```java
package com.journal.backendJournal;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@ConfigurationProperties(prefix = "ibm.watson.nlu")
@Configuration()
public class WatsonConfig {

	private String apikey;

	private String url;

	private String version;
	public String getApikey() {
		return apikey;
	}

	public void setApikey(String apikey) {
		this.apikey = apikey;
	}

	public String getUrl() {
		return url;
	}

	public void setUrl(String url) {
		this.url = url;
	}

	public String getVersion() {
		return version;
	}

	public void setVersion(String version) {
		this.version = version;
	}

}
```

4. **Verify Autowiring:** Ensure that your `EmotionAnalysisService` class is correctly autowiring the `WatsonConfig`:

```java
@Autowired
private WatsonConfig watsonConfig;
```

### 5. Using the [EmotionAnalysisService](https://github.com/HongVoDev/Java-Angular_the-word-project/blob/27cfef38d7aa1e0dfec5daf741507f9db4d4fcbf/backendJournal/src/main/java/com/journal/backendJournal/EmotionAnalysisService.java)

Now that you've configured your application, you can use the `EmotionAnalysisService` to analyze text and determine the dominant emotion. Here's a reminder of how the service is used, you can create your own sentiment analysis rules:

```java
@Service
public class EmotionAnalysisService {
// ... (other code)

@Autowired
private WatsonConfig watsonConfig;

public String analyzeEmotion(String text) {
// ... (rest of the code)
}
}
```

To use it, inject this service into your controller or another service and call the `analyzeEmotion()` method, passing the text you want to analyze:

```java
@Autowired
private EmotionAnalysisService emotionAnalysisService;

public String processText(String text) {
String emotion = emotionAnalysisService.analyzeEmotion(text);
return "The dominant emotion is: " + emotion;
}
```

### Troubleshooting

* **Invalid API Key:** Double-check that you've copied the API key correctly and that it's properly configured in your `application.properties` (or `application.yml`) file.

* **Invalid URL:** Verify that the URL is correct and matches the region where you provisioned your Natural Language Understanding service instance.

* **Permissions Issues:** Ensure that your IBM Cloud account has the necessary permissions to access the Natural Language Understanding service.

* **Dependencies:** Make sure you have the correct dependencies in your `pom.xml` (or `build.gradle`) file:

```xml

com.ibm.watson
natural-language-understanding
4.5.1


com.ibm.cloud
sdk-core
9.7.0

```

* **Version Compatibility:** Ensure that the version of the `natural-language-understanding` library is compatible with the version of the Watsonx.ai service you are using.

By following these steps, you should be able to successfully integrate IMDB Watsonx.ai sentiment analysis into your Spring Boot application. If you encounter any issues, consult the IBM Cloud documentation or seek assistance from the community.