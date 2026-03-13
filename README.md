git clone https://github.com/your-username/estate-website.git
cd estate-website
# Install frontend dependencies
cd client
npm install

# Install backend dependencies
cd ../server
npm install
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLOUDINARY_URL=your_cloudinary_link
# Run backend (from server folder)
npm run dev

# Run frontend (from client folder)
npm start
