### Getting Started with ESP32 Development in VSCode  

To familiarize ourselves with the **ESP32 development workflow** in VSCode, we will go through the **Hello World** example provided by ESP-IDF.  

🚀 **Beginners must read this section**—it covers:  
- How to **write** code  
- How to **compile** code  
- How to **flash** code to the ESP32  

This guide will also introduce **the ESP-IDF plugin interface** in VSCode and explain the functions of its various icons.

---

## 3.1 Preparing the `hello_world` Example  

### 📁 **Creating a Workspace Folder**  
First, create a new folder on your hard drive for this experiment. **Ensure that:**  
✅ The folder path contains **only English characters**  
✅ The folder name **does not contain spaces**  

**Example:**  
I created a folder named **esp32s3** on my **D: drive**, so my workspace path is:  
```plaintext
D:\esp32s3
```

### 📂 **Copying the `hello_world` Example**  
ESP-IDF provides many **example projects**, located in:  
```plaintext
<IDF folder>\examples
```  
The **Hello World** example is under:  
```plaintext
<IDF folder>\examples\get-started\hello_world
```  
Copy the entire `hello_world` folder to your **workspace folder**. After copying, the new path should be:  
```plaintext
D:\esp32s3\hello_world
```

---

## 3.2 **Opening the Project in VSCode**  

### ✅ **Method 1: Manually Copying the Folder**  
If you copied the `hello_world` folder manually, open **VSCode**, then:  
1. Click on **File** → **Open Folder**  
2. Navigate to **D:\esp32s3\hello_world**  
3. Click **Select Folder** to open the project  

---

### ✅ **Method 2: Using VSCode to Open the Example**  
Alternatively, you can directly **open the example in VSCode**:  
1. Open **VSCode**  
2. Click on **File** → **Open Folder**  
3. Navigate to **D:\esp32c3\hello_world**  
4. Click **Select Folder**  

---

### 🔍 **Exploring the Project Structure**  

Once the project is opened, **expand the folder structure** in VSCode:  
- In the **left panel** (Explorer view), click the `>` symbol next to **main** to expand the folder.  
- You will see the file **hello_world_main.c**.  

📝 Click on **hello_world_main.c** to open it in the **editor window (right side)**.  

This file contains the **ESP32's main program**.  
- The **`app_main`** function inside this file is the **entry point** of the program.  

Before running the project, let’s first **understand the project structure**. 🚀

