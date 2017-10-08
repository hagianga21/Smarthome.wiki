We can create React Native project by the following steps:    
**Step 1:** Install Android Studio. In Environment Variables... we add **ANDROID_HOME** with **C:\Users\Giang\AppData\Local\Android\sdk** and install Java 8 SE then create **JAVA_HOME** with **C:\Program Files\Java\jdk1.8.0_144**    
**Step 2:** In SDK Manager set up:    
Android SDK Build-tools version 23.0.1     
Android 6.0 (API 23)    
SDK Platform-tools     
**Step 3:** Edit **PATH** with **C:\Users\Giang\AppData\Local\Android\sdk\platform-tools**    
**Step 4:** create project by:    
**npm install -g react-native-cli**
**react-native init SmartHome**
 And wait for a lot of mins    
If debugging with real device:     
**Step 5:** Check device with **adb devices**     
**Step 6:** **adb reverse tcp:8081 tcp:8081**     
**Step 7:** run server by **react-native start       
**Step 8:** **react-native run-android**         
      
With react native text to speech: install https://github.com/ak1394/react-native-tts    