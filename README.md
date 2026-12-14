# 🤖 AI DeskBot – Smart Voice-Enabled AI Desktop Companion

## 📌 Project Overview

AI DeskBot is an intelligent, voice-enabled desktop companion designed to make human-computer interaction more natural, interactive, and engaging. Built using an **ESP32 microcontroller**, this project combines embedded systems, voice technology, cloud-based AI, and an animated OLED display to create a compact personal AI assistant.

Unlike traditional desktop assistants that rely entirely on text-based interaction, AI DeskBot allows users to communicate through voice. It captures spoken input using an INMP441 microphone, processes requests through a cloud-based backend integrated with **Google Gemini AI**, and delivers responses through a speaker. The OLED display provides an animated robot face and displays important information, including conversations and device status.

The primary goal is to develop an affordable and interactive AI companion that brings the experience of an intelligent assistant to a physical desktop device.

## ✨ Key Features

- **Voice Interaction:** Communicate with the assistant using a microphone and speaker.
- **Gemini AI Integration:** Uses Google's Gemini AI for intelligent conversational responses.
- **Animated OLED Face:** Displays a robot character with expressive facial animations.
- **Speech Recognition:** Converts spoken input into text through speech-to-text processing.
- **Text-to-Speech:** Converts AI-generated responses into speech.
- **Conversation Display:** Displays recognized questions and AI-generated answers on the OLED screen.
- **Wi-Fi Connectivity:** Connects to cloud services for AI processing.
- **Device Status Monitoring:** Designed to display Wi-Fi, Bluetooth, battery percentage, and charging status.
- **Compact Design:** Combines multiple components into a small desktop companion.

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM | Main microcontroller |
| 0.96-inch OLED (128×64 I2C) | Animated face and text display |
| INMP441 Microphone | Captures voice input |
| MAX98357A Amplifier | Amplifies digital audio output |
| 4Ω 3W Speaker | Plays voice responses |
| 470µF Capacitor | Power supply filtering |
| LiPo Battery (3.7V) | Portable power source (planned integration) |

## 💻 Software and Technologies

- **Programming Language:** C++
- **Embedded Development:** Arduino Framework
- **IDE:** Visual Studio Code
- **Build System:** PlatformIO
- **AI Model:** Google Gemini
- **Communication:** Wi-Fi and HTTP APIs
- **Backend:** Cloud-based API backend
- **Display Library:** Adafruit SSD1306 and Adafruit GFX
- **Audio:** I2S communication

## ⚙️ How It Works

The AI DeskBot follows a simple voice-assistant workflow:

1. **Voice Input:** The INMP441 microphone captures the user's voice.
2. **Audio Processing:** The ESP32 collects audio data and sends it to the backend through Wi-Fi.
3. **Speech Recognition:** The backend converts the audio into text.
4. **AI Processing:** The recognized text is sent to Gemini AI to generate an appropriate response.
5. **Response Generation:** The backend prepares the AI-generated response.
6. **Voice Output:** Text-to-speech converts the response into audio, which is played through the MAX98357A amplifier and speaker.
7. **OLED Display:** The OLED displays the conversation and updates the robot's facial expressions.

## 🏗️ System Architecture

```text
             USER
               |
               v
       INMP441 MICROPHONE
               |
               v
          ESP32-WROOM
               |
          Wi-Fi Network
               |
               v
       CLOUD BACKEND API
               |
        Speech-to-Text
               |
               v
          GEMINI AI
               |
        AI Response
               |
               v
         Text-to-Speech
               |
               v
          ESP32-WROOM
             /    \
            v      v
       OLED       MAX98357A
      DISPLAY      AMPLIFIER
                      |
                      v
                   SPEAKER
```

## 🚀 Project Objectives

- Develop a low-cost voice-enabled AI desktop assistant.
- Integrate Gemini AI with an ESP32-based embedded device.
- Implement speech recognition and voice response capabilities.
- Create an animated and interactive OLED interface.
- Explore the integration of embedded systems with cloud-based AI services.
- Build a compact personal assistant with scope for future enhancements.

## 🔮 Future Enhancements

- Wake-word detection for hands-free activation.
- More expressive OLED animations and facial reactions.
- Bluetooth connectivity and device control.
- Battery monitoring and charging indicators.
- Personalized responses and conversation history.
- Smart home device integration.
- Customizable assistant personality.
- Improved audio processing and noise reduction.

## 🎯 Project Vision

AI DeskBot aims to demonstrate how embedded hardware and modern generative AI can work together to create an interactive physical assistant. By combining ESP32, Gemini AI, voice processing, and OLED animations, this project explores the possibilities of bringing cloud-based intelligence into everyday desktop devices.

**AI DeskBot – A little companion with a big brain!** 🤖

---

## 👨‍💻 Development

This project is being developed as a hands-on exploration of embedded systems, IoT, voice technology, and AI integration. It is an evolving project, with hardware testing and software development being carried out in individual milestones.
