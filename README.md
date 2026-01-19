📱 Phone Number Location Tracker (Python)
🌍 Find Approx Location, Carrier & Map from Any Mobile Number
🚀 Project Overview

This Python project helps you analyze a mobile number and extract:

✨ Country
✨ Region (State/City – if available)
✨ Mobile Carrier
✨ Approx Latitude & Longitude
✨ Interactive Map (HTML)

⚠️ Note:
This project shows approximate telecom-region location, not live GPS tracking (for legal & privacy reasons).

🧠 How It Works

1️⃣ Reads your mobile number
2️⃣ Uses phonenumbers library to detect:

Country 🌐

Region 📍

Carrier 📡

3️⃣ Uses OpenCage API to convert region → coordinates
4️⃣ Uses Folium to generate a map 🗺️
5️⃣ Saves result into mylocation.html

📂 Project Structure
📁 phone-location-tracker/
│
├── 📄 main.py        # Main Python script
├── 📄 myphone.py     # Your mobile number
├── 📄 mylocation.html  # Generated map file
└── 📄 README.md      # Project documentation

🛠️ Requirements

Install required libraries:

pip install phonenumbers
pip install opencage
pip install folium

🔑 Setup
1️⃣ Add Your Mobile Number

Edit myphone.py:

number = "+919876543210"   # Replace with your real number

2️⃣ Add Your OpenCage API Key

In main.py:

key = "YOUR_OPENCAGE_API_KEY"


👉 Get free key from:
https://opencagedata.com

▶️ Run the Project
python main.py

📊 Sample Output
Valid: True
Country: India
Region: Gujarat
Carrier: Jio
Latitude: 22.2587
Longitude: 71.1924
Map saved as mylocation.html

🗺️ Map Output

After running, open:

mylocation.html


You’ll see a beautiful interactive map with:
📍 Marker
📡 Carrier name
🌍 Region info

⚠️ Important Disclaimer

🚫 This project does NOT track real-time location
🚫 It does NOT hack or spy
🚫 It does NOT access telecom databases

✔ It only uses public & legal APIs
✔ Works at city/state level only
✔ Built for learning & demo purposes

💡 What You Learn From This Project

✔ Python libraries
✔ API integration
✔ JSON parsing
✔ Error handling
✔ Data visualization
✔ Real-world project workflow
✔ Ethical hacking awareness

🎯 Future Improvements

✨ Add GUI (Tkinter)
✨ Add IP-based tracking
✨ Add WhatsApp-style UI
✨ Add database logging
✨ Add multiple number support

🤝 Contributing

Feel free to fork this repo and add:

🛠 New features
🐞 Bug fixes
🎨 UI improvements

Pull requests are welcome 😄

❤️ Author

👨‍💻 Arjun
🎯 MERN Stack Learner | Python Developer
🌐 Passionate about Real-World Projects

⭐ Support

If you like this project:

🌟 Star this repo
🍴 Fork it
📢 Share it
