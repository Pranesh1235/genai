# Live Interactive AI Product Assistant

A sophisticated AI-powered product demonstration system that combines real-time conversation, text-to-speech, and synchronized video playback to create an engaging customer experience.

## Features

🤖 **AI-Powered Conversations**: Uses Google Gemini AI for intelligent product discussions
🎤 **Voice Recognition**: Supports speech-to-text for hands-free interaction
🔊 **Text-to-Speech**: AI responds with natural voice synthesis
🎥 **Synchronized Video**: Visual effects sync with AI speech
📱 **Responsive Design**: Works on desktop and mobile devices
🛒 **Product Integration**: Built-in product information and purchase flow

## Setup Instructions

### 1. API Key Configuration
Replace the API key in `script.js`:
```javascript
this.apiKey = 'YOUR_GEMINI_API_KEY_HERE';
```

### 2. File Structure
```
project-folder/
├── index.html          # Main HTML file
├── script.js           # JavaScript functionality
└── README.md          # This file
```

### 3. Running the Application

#### Option A: Simple HTTP Server (Python)
```bash
# Navigate to project folder
cd your-project-folder

# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Open browser to: http://localhost:8000
```

#### Option B: Node.js HTTP Server
```bash
# Install http-server globally
npm install -g http-server

# Navigate to project folder and start server
cd your-project-folder
http-server

# Open browser to displayed URL (usually http://localhost:8080)
```

#### Option C: Live Server (VS Code Extension)
1. Install "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## Usage Guide

### Getting Started
1. Open the application in your browser
2. The AI will automatically start with a welcome message
3. Click "Start Demo" for a product introduction

### Interaction Methods

#### Text Chat
- Type questions in the chat input
- Press Enter to send
- AI responds with product information

#### Voice Commands
- Click the "🎤 Voice" button
- Speak your question clearly
- AI will process and respond vocally

#### Demo Controls
- **Start Demo**: Begins automated product presentation
- **🎤 Voice**: Toggles voice recognition
- **Stop**: Interrupts current AI speech

### Sample Questions to Try
- "Tell me about this painting"
- "What's the price?"
- "How is it made?"
- "What are the dimensions?"
- "I want to buy this"
- "What makes this special?"

## Product Information

The system comes pre-configured with Madhubani painting data:
- **Name**: Madhubani Painting
- **Price**: ₹1,500
- **Description**: Vibrant artwork with peacock and floral motifs
- **Features**: Handmade paper, natural vegetable dyes
- **Origin**: Bihar, India
- **Dimensions**: 12x16 inches

## Customization

### Adding New Products
Edit the `productData` object in `script.js`:
```javascript
this.productData = {
    name: "Your Product Name",
    price: "Your Price",
    description: "Product description...",
    features: ["Feature 1", "Feature 2"],
    // Add more fields as needed
};
```

### Styling Modifications
- Edit CSS in `index.html` `<style>` section
- Modify colors, fonts, layout as needed
- Responsive breakpoints included for mobile

### AI Behavior
- Modify the `createProductPrompt()` method
- Adjust `generationConfig` parameters
- Add fallback responses in `getFallbackResponse()`

## Browser Compatibility

### Required Features
- **Speech Recognition**: Chrome, Edge, Safari (latest versions)
- **Speech Synthesis**: All modern browsers
- **Fetch API**: All modern browsers
- **ES6 Classes**: All modern browsers

### Recommended Browsers
- Google Chrome (best speech recognition)
- Microsoft Edge
- Safari (macOS/iOS)
- Firefox (limited speech features)

## Troubleshooting

### Common Issues

#### API Key Errors
- Ensure Gemini API key is valid
- Check API quotas and billing
- Verify network connectivity

#### Speech Recognition Not Working
- Use HTTPS (required for microphone access)
- Grant microphone permissions
- Try Chrome browser for best compatibility

#### No Voice Output
- Check browser audio settings
- Ensure speakers/headphones connected
- Try different browser

#### CORS Errors
- Must run from HTTP server (not file://)
- Use one of the suggested server methods

## Technical Details

### Architecture
- **Frontend**: Vanilla HTML/CSS/JavaScript
- **AI Service**: Google Gemini 2.0 Flash
- **Speech**: Web Speech API
- **Styling**: CSS Grid, Flexbox, Animations

### API Integration
```javascript
// Gemini API call structure
const response = await fetch(
    `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${apiKey}`,
    {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(requestBody)
    }
);
```

### Performance Optimization
- Efficient DOM manipulation
- Debounced speech recognition
- Optimized API calls
- Responsive image handling

## Future Enhancements

### Possible Additions
- Real video integration
- Multiple product support
- User authentication
- Purchase processing
- Analytics tracking
- Multi-language support
- Custom voice training

### Integration Options
- E-commerce platforms
- CRM systems
- Payment gateways
- Inventory management
- Customer support tools

## License

This project is open source and available under the MIT License.

## Support

For issues or questions:
1. Check browser console for errors
2. Verify API key configuration
3. Test with different browsers
4. Check network connectivity

---

**Note**: This is a demonstration system. For production use, implement proper security measures, error handling, and user authentication.
