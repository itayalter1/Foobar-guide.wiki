
# Initial Setup 🛠️

Before beginning the installation of the specific project components, ensure that the necessary foundational software is installed on your machine:

- **Node.js & npm**:  
  If not already installed, download and install Node.js (which includes npm) from the official [Node.js website](https://nodejs.org/).

- **MongoDB**:  
  If you need to install MongoDB, follow the instructions on the [MongoDB official documentation](https://docs.mongodb.com/manual/installation/).

- **C++ Compiler**:  
  A C++ compiler is essential for building the C++ components. Suitable compilers include GCC for Linux, and Xcode for macOS.

- **CMake**:  
  For installing CMake and the necessary C++ libraries, you can find the installation guide on the [CMake official website](https://cmake.org/install/).

- **Android Studio & Android SDK**:  
  Download and install Android Studio from the official [Android Developer website](https://developer.android.com/studio). Follow the setup instructions to configure the Android SDK and necessary development tools.

- **Docker**:  
  Ensure Docker is installed on your machine before proceeding. You can download and install Docker from the official [Docker website](https://www.docker.com/get-started).

---

# MongoDB Configuration 🗄️

### Start MongoDB Server (Skip if MongoDB is already running):
Open the terminal and start the MongoDB server with the following command (replace the path with your MongoDB server's data directory path):

```bash
mongod --dbpath=/path/to/your/mongodb/database
```

---

# C++ Environment and Bloom Filter Setup 💻

### Install CMake and necessary libraries:

```bash
sudo apt-get update
sudo apt-get install libgtest-dev cmake
```

### Clone the C++ repository:

```bash
git clone https://github.com/YZohar8/Foobar-Bloom-filter.git
cd Foobar-Bloom-filter
git checkout Part-4
```

### Build the project using CMake:

```bash
rm -rf build
cmake -B build -S .
cmake --build build
```

### Run the BloomFilter application:

```bash
./build/MainApp
```

---

# Docker Setup 🐳

Before running the Docker container for this project, ensure that Docker is installed and operational on your machine. The Docker container must be correctly set up and active to execute the following components successfully. The Dockerfile for this project is located in the Bloom Filter repository, which you can access [here](https://github.com/RoeeHashai/BloomFilter).

Use the command below to start the Docker container, replacing `8081:8081` with your desired port mapping if you are not using the default port:

```bash
docker run -i -t -p 8081:8081 <your-dockerhub-username>/bloom-filter-server:<tag>
```

### Important:  
If you change the port on which the application listens, remember to modify the `EXPOSE` directive in the Dockerfile to match the new port, and adjust the port mapping in the command above accordingly. For example, if you wish to use port `8090`, change the EXPOSE line in the Dockerfile to `EXPOSE 8090` and adjust the `docker run` command to `-p 8090:8090`. This ensures that the Docker container is set up to forward the correct port.

---

# Node.js Server Setup 🖥️

### Clone the repository and switch to the desired branch:

```bash
git clone https://github.com/YZohar8/foobar-server.git
cd Foobar-Bloom-filter
git checkout part_4_final
```

### Install Node.js dependencies:

```bash
sudo apt update
sudo apt install -y nodejs npm
```

### Configure the environment and initialize the database:

```bash
node setupConfig.js
```
is create .env file and try to add url to blacklist if in bloom-filter don't run in 127.0.0.1 run **node setupConfig.js**
go to config/.env and change this:
HOST_BLOOM_FILTER
after this tun again **node setupConfig.js**

### if you want add details to DB (its run only if DB empty):
```bash
node reload.js
```

### Launch the application server:

```bash
node app.js
```

---

# Android Studio Setup 📱

### Clone the repository:

```bash
git clone https://github.com/YZohar8/foobar-server.git
git checkout part-3
```

### Open the Android Project:
- Open Android Studio and select **"Open an Existing Project"**.  
- Navigate to your project directory and select the Android project folder.

### Sync Project with Gradle Files:
- To ensure all the dependencies are properly set up, click on the **"Sync Project with Gradle Files"** button in the toolbar. This will download the necessary Gradle files and set up your project environment.

### Ensure your Android device is connected or configure an emulator to run the app.
- Click on **'Run'** ('▶') in Android Studio to build and deploy the application to your Android device or emulator.

---

# Instructions for Changing Server URL 🌐

The default server URL is set to `http://10.0.2.2:8080/api/`. You should only need to modify this if you are connecting to a server that is not hosted locally or if there's a need to use a different port or domain.

### Steps to change the server URL:
1. Navigate and open **foobar-android\app\src\main\java\com\example\foobar_android\global\Variabels.java** file in a text editor or within Android Studio.
2. Find the line:
   ```xml
       public static final String BASE_URL = "http://10.0.2.2:8080/";
   ```
3. Change the URL within the `<string>` tags to the desired server URL. For example:
   ```xml
   public static final String BASE_URL = http://your-new-server-ip/;
   ```
4. Save the `Variabels.java` file after making the modifications.
5. Rebuild the app to ensure the changes are applied.

---

# System Environment Variables ⚙️

in the Node.js Server:
The installation comes with predefined environment variables in the config/.env. You may choose to use these default settings or modify them according to your specific requirements:

- **CONNECTION_STRING**: MongoDB connection string (Default: `mongodb://localhost:27017/foobar`)
- **PORT**: The port on which the Node.js server will run (Default: `8080`)
- **JWT_SECRET**: Secret key for JWT authentication (Default: `'secret'`)
- **PORT_BLOOM_FILTER**: The port on which the bloom-filter server will run (Default: `'8081'`)
- **HOST_BLOOM_FILTER**: The ip on which the bloom-filter server will run (Default: `'127.0.0.1'`)

if you want to change go to config/.env in Node.js Server and change. and run after node setupConfig.js.
---
