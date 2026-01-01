# QR Code Generator

A simple Node.js command-line application that generates QR codes from URLs and saves them as PNG images.

## 🌟 Features

- **Interactive Input**: Prompts user to enter a URL
- **QR Code Generation**: Converts URLs into QR code images
- **File Storage**: Saves generated QR code as `qrcode.png`
- **URL Logging**: Stores the input URL in `URL.txt` for reference
- **User-Friendly**: Simple and intuitive command-line interface

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm (Node Package Manager)

## 🚀 Installation

1. Navigate to the project directory:
   ```bash
   cd "2. Back-End/2.4 QR Code Project"
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

This will install the required packages:
- **inquirer**: Interactive command-line prompts
- **qr-image**: QR code generation library

## 💻 Usage

Run the application:
```bash
node index.js
```

The program will:
1. Prompt you to enter a URL
2. Generate a QR code from the URL
3. Save the QR code as `qrcode.png`
4. Save the URL to `URL.txt`

### Example:
```
? Type your URL:  https://www.example.com
The file has been saved!
```

This creates:
- `qrcode.png` - The generated QR code image
- `URL.txt` - The URL you provided

## 📁 Project Structure

```
2.4 QR Code Project/
├── index.js              # Main application file
├── solution.js           # Solution reference
├── package.json          # Project metadata and dependencies
├── package-lock.json     # Locked dependency versions
├── qrcode.png           # Generated QR code (created on first run)
├── URL.txt              # Saved URL (created on first run)
└── node_modules/        # Installed dependencies
```

## 🛠️ Technologies Used

- **Node.js** - JavaScript runtime
- **inquirer** - Interactive CLI prompts
- **qr-image** - QR code image generation
- **fs (File System)** - File writing and management

## 📚 How It Works

1. The application uses `inquirer` to prompt the user for a URL
2. The `qr-image` library converts the URL into a QR code image
3. The QR code is piped directly to a PNG file using Node's `fs.createWriteStream()`
4. The original URL is written to a text file for reference
5. A success message confirms the files have been saved

## 🔄 Output Files

After running the application:
- **qrcode.png**: A scannable QR code image that links to the entered URL
- **URL.txt**: A text file containing the URL you provided

## 💡 Possible Enhancements

- Add command-line arguments to specify custom output filenames
- Generate multiple QR codes in batch
- Add error handling for invalid URLs
- Support for different image formats (JPEG, SVG)
- Add a feature to display the QR code in the terminal
- Create a web interface for easier use

## 📝 License

ISC License

---

Created by Adib Ridoy
