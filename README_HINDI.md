# CSY Voice Assistant — Native Android starter

**Wake word लक्ष्य:** चैतन  
**भाषाएँ:** हिंदी + मराठी  
**प्रोजेक्ट:** Android / Java, पूरी तरह स्थानीय ऐप ढाँचा

## इस शुरुआती बिल्ड में
- CSY डार्क UI और सफेद ग्लो लोगो टेक्स्ट
- Torch on/off बटन
- मीडिया वॉल्यूम 25/50/75/100%, ऊपर/नीचे और mute
- Device Admin अनुमति के बाद फोन लॉक\n- ऐप खुला रहने पर दो ताली पहचानकर स्क्रीन लॉक (प्रारंभिक acoustic detector)
- कॉल के लिए डायलर खोलना (किसी संपर्क को अपने-आप कॉल नहीं करता)

## दो ताली से स्क्रीन लॉक\nऐप में **दो ताली से स्क्रीन बंद** दबाएँ। पहली बार माइक्रोफोन अनुमति और Device Admin अनुमति दें। दो तेज़ ताली लगभग 1.2 सेकंड के भीतर पहचानने पर फोन लॉक होगा। यह शुरुआती ध्वनि-स्तर आधारित पहचान है; आसपास के शोर के अनुसार संवेदनशीलता बदल सकती है। अब प्रोजेक्ट में माइक्रोफोन Foreground Service का प्रारंभिक ढाँचा भी है। ऐप के अंदर **स्क्रीन बंद होने पर भी ताली सुनें** दबाने पर स्थायी नोटिफिकेशन के साथ सेवा चलती है और दो ताली पर (Device Admin सक्रिय होने पर) फोन लॉक करती है। Android/OEM बैटरी प्रबंधन सेवा रोक सकता है; यह हर परिस्थिति में गारंटीकृत नहीं है।\n\n## महत्वपूर्ण स्थिति

## अभी शामिल नहीं
- Wake word detection
- हिंदी/मराठी offline speech-to-text मॉडल
- स्क्रीन बंद होने पर लगातार माइक्रोफोन सेवा
- नाम बोलकर संपर्क चुनना और कॉल करना
- कॉल के दौरान speaker routing / call volume नियंत्रण

इन सुविधाओं के लिए डिवाइस पर चलने वाले ASR/KWS मॉडल, Android microphone foreground service, संपर्क अनुमति और अलग-अलग फोन पर परीक्षण आवश्यक है। इंटरनेट से कोई AI API नहीं बुलाया जाता; मॉडल फ़ाइलें APK में जोड़ने पर ऐप ऑफलाइन चल सकता है।

## APK बनाना
GitHub पर इस फ़ोल्डर को repository में अपलोड करें। Actions टैब से **Build CSY Voice Assistant APK** चलाएँ। सफल build के बाद `CSY-Voice-Assistant-debug` artifact से APK प्राप्त होगा।

## जरूरी


## Offline Hindi-Marathi AI engine integration (in progress)
- Sherpa-ONNX Android runtime dependency is configured through JitPack.
- CI workflow fetches the INT8 AI4Bharat IndicConformer ONNX model and tokens into APK assets. After that build, runtime recognition is designed to work without internet.
- The model card lists Hindi and Marathi support and a model size around 188 MB. Model attribution/license: MIT as described by the model publisher.
- `VoiceCommandRouter.java` maps recognized Hindi/Marathi text to local actions and includes the wake phrase variants for “चैतन”.



## Streaming Hindi-Marathi voice engine integration
- Added `IndicSpeechEngine.kt` using Sherpa-ONNX `OnlineRecognizer` streaming API.
- Added `ListeningService` callback integration: it listens for “चैतन/चैतन्य/चेतन”, then accepts a command for 10 seconds.
- Hindi/Marathi torch, lock, volume and speaker routing phrases are mapped to local device actions.
- The multilingual INT8 ONNX model and tokens are downloaded during CI build and bundled into APK assets. After installation, voice recognition itself does not require internet.
- Model publisher states Hindi and Marathi are among the supported languages and describes the quantized model as mobile-oriented. Model size is approximately 188 MB. See model card: https://huggingface.co/meetsync/indic-conformer-onnx-sherpa



## Double-clap retained
The shared microphone stream now also checks for two loud acoustic peaks within 1.2 seconds and locks the device (when Device Admin is active). This is a simple threshold detector, not a trained clap classifier; loud noises can trigger it, so it needs on-device sensitivity testing.


## Build notes
The sherpa-onnx dependency coordinates follow the official Android Java API instructions. The CI build embeds the 188 MB multilingual model into the APK; this makes the installed app capable of offline recognition but means the APK will be large and the first GitHub Actions build can take time. No model is downloaded by the app at runtime.


## Final source cleanup
- Fixed the sherpa-onnx JitPack dependency coordinates to `com.github.k2-fsa:sherpa-onnx:v1.13.5`.
- Added runtime CAMERA permission handling before flashlight access.
- Added microphone permission callback and refreshed the setup instructions in the app UI.
- Wake phrase is currently transcript matching (“चैतन/चैतन्य/चेतन”) on the ASR output, not a dedicated wake-word neural model. Always-on ASR can consume battery and may be paused by Android/Oppo background policies.
- Voice-triggered contact calling is not yet implemented; the current call button only opens the phone dialer. Speaker routing during cellular calls is device/Android-policy dependent.

## वर्तमान वास्तविक स्थिति
- सोर्स कोड में microphone foreground service, Sherpa-ONNX streaming ASR, wake phrase text matching, torch/volume/lock actions और two-clap threshold detector जुड़े हैं।
- CI workflow Android SDK 35 और Gradle 8.9 सेट करके INT8 मॉडल डाउनलोड कर APK build करने के लिए तैयार है।
- इस चैट के workspace में Android SDK/Gradle उपलब्ध नहीं है; इसलिए APK compile, install या Oppo K13 5G पर परीक्षण नहीं हुआ है।
- आवाज से किसी संपर्क को चुनकर कॉल लगाना अभी बाकी है। मौजूदा कॉल बटन केवल डायलर खोलता है। मोबाइल कॉल के दौरान स्पीकर/कॉल वॉल्यूम पर नियंत्रण Android डिवाइस और कॉल नीति पर निर्भर है।
- Wake phrase ASR transcript में शब्द मिलाकर पहचाना जाता है; यह dedicated wake-word model नहीं है। लगातार ASR बैटरी खर्च करेगा और Android/Oppo इसे रोक सकता है।


## आधिकारिक ऐप आइकन
CSY Voice Assistant के लिए स्वीकृत CSY गोल्ड-ब्लू-पर्पल माइक्रोफोन डिज़ाइन को Android launcher icon के रूप में जोड़ा गया है। यह icon विभिन्न स्क्रीन density के लिए mipmap संसाधनों में शामिल है।
