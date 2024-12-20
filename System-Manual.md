# Bull & Bear System Manual

## System Requirements

### Minimum Hardware Requirements:
- **RAM**: 4 GB
- **CPU**: Dual-core processor
- **Storage**: 10 GB available disk space

### Supported Operating Systems:
- **Web Application**:
  - Windows 7 or later
  - Mac OS X 10.6 or later
  - Ubuntu 9.10 or later
- **Mobile Application**:
  - Android 8.0 (API Level 26) or later

---

## Installation Instructions

### Running the Application Locally
To run the backend in your local machine, follow the steps below. Make sure you have Docker installed on your system. Also ensure that you can run Docker Compose commands. Then follow these steps:

1. Clone the repository:
   ```
   git clone https://github.com/bounswe/bounswe2024group2.git
   cd bounswe2024group2
   ```
2. Build and start the application:
   ```
   docker compose build
   docker compose up -d
   ```

After setup:
- **API**: Available at `http://localhost:8000`
- **Annotations Server**: Available at `http://localhost:8001`
- **WEB**: Available at `http://localhost:3000`
- **MAILHOG**: View emails at `http://localhost:8025`

### Running the Mobile Application Locally
To execute the mobile app in your local machine, necessary configurations should be applied as stated in the official [React Native startup documentation](https://reactnative.dev/docs/environment-setup).

#### Run the Application for the First Time
1. Clone the repository and navigate to the mobile directory:
   ```
   git clone https://github.com/bounswe/bounswe2024group2.git
   cd ./mobile
   ```
2. Install dependencies:
   ```
   npm install
   ```
3. Build and run the Android application:
   ```
   npx react-native run-android
   ```

#### Execution After the First Build
For subsequent executions, start the application using:
   ```
   npm start
   ```
Follow the instructions in the command line to interact with the app on your local Android emulator.