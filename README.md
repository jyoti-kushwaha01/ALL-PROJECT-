# All Projects

This repository contains four separate projects:
1. `real-estate-platform/` — Real Estate Platform
2. `restaurant-reservation/` — MERN restaurant reservation project
3. `customer-trends-analysis/` — Customer trends analysis using SQL, Python and Power BI
4. `shopnest-ecommerce/` — ShopNest MERN e-commerce project

Each project is kept in its own folder. Open the individual project README (if present) for setup and run instructions.
hlo
4 project
1. Real Estate Platform
A full-stack real estate web application where users can explore properties, connect with sellers, and manage property listings. The platform includes separate experiences for buyers, sellers, and administrators.
Features
- User authentication – registration, login, and password-reset flow.
- Property browsing – view property listings and property details.
- Property search and filters – filter listings by city, area, pincode, property type, BHK, furnishing, amenities, and price range.
- Seller dashboard – add and edit property listings.
- Property images – upload and manage property photos using Cloudinary.
- Buyer–seller communication – start chats between buyers and sellers.
- Contact form – send enquiries to the platform.
- Admin dashboard – access administrative pages and user management.
- User profile – shared profile section for platform users.
Tech Stack
- Frontend: React (JSX), CSS
- Backend: Node.js, Express.js
- Database: MongoDB with Mongoose
- Image storage: Cloudinary
- Email: Brevo email service
Project Structure
RealState-Platform/
├── backend/
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── contact.controller.js
│   │   └── property.controller.js
│   ├── models/
│   │   └── property.model.js
│   ├── routes/
│   │   └── chat.routes.js
│   ├── utils/
│   │   └── sendEmail.js
│   └── testing.data.txt
└── frontend/
    ├── public/
    └── src/
        ├── assets/
        ├── components/
        ├── pages/
        │   ├── admin/
        │   ├── auth/
        │   ├── seller/
        │   └── shared/
        ├── App.jsx
        └── index.css
 Main Modules
Buyer / General User
- Browse available properties.
- View detailed property information.
- Contact sellers and use chat functionality.
- Manage profile and account access.
Seller
- Add new property listings.
- Edit existing listings.
- Manage property information and images.
Admin
- Access the admin dashboard.
- View and manage users.
Setup
The uploaded project archive contains the application source files but does not include package.json files or environment configuration. Add the required project configuration files before installing dependencies and running the application.

You will also need to configure the environment variables and service credentials used by the backend, including MongoDB and the relevant Cloudinary and email-service settings.
Notes
- Keep API keys, database credentials, and other secrets in environment variables.
- Do not commit .env files or private credentials to GitHub.
- Configure the frontend and backend API URLs for your own local or deployed environment.
Project: Real Estate Platform

2. MERN Stack Restaurant Reservation
A restaurant website built with the MERN stack. Visitors can explore the restaurant, view popular dishes, and submit a table reservation request through an online form.

Features
- Restaurant landing page with navigation and hero section.
- About, menu, restaurant qualities, team, and footer sections.
- Popular dishes displayed from local JSON data.
- Reservation form that collects first name, last name, email, phone number, date, and time.
- Backend API to validate and save reservation requests.
- MongoDB database integration using Mongoose.
- Reservation success page and not-found page.
- Toast notifications for reservation feedback.
Tech Stack
Frontend
- React 18
- Vite
- React Router DOM
- Axios
- React Hot Toast
- React Icons
- CSS
Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- dotenv
- CORS
- cookie-parser
- Validator
Project Structure
MERN_STACK_RESTAURANT_RESERVATION/
├── backend/
│   ├── controller/
│   │   └── reservation.js
│   ├── database/
│   │   └── dbConnection.js
│   ├── middlewares/
│   │   └── error.js
│   ├── models/
│   │   └── reservation.js
│   ├── routes/
│   │   └── reservationRoute.js
│   ├── app.js
│   ├── server.js
│   └── package.json
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   ├── Pages/
    │   ├── App.jsx
    │   ├── App.css
    │   └── main.jsx
    ├── index.html
    └── package.json
Getting Started
1. Clone the repository
 git clone <your-repository-url>
cd MERN_STACK_RESTAURANT_RESERVATION-main
2. Configure the backend
cd backend
npm install
   Create a .env file inside the backend folder:
   PORT=4000
MONGO_URI=your_mongodb_connection_string

Important NotesUse your own MongoDB connection string. Keep .env private and do not upload it to GitHub.

Start the backend:
- Start MongoDB connectivity by providing a valid MONGO_URI in the backend .env file.
- The frontend currently uses a local backend URL (http://localhost:4000). Update it if the backend is deployed elsewhere.
- The reservation model expects an 11-character phone number.
- Never commit database credentials or other secrets to a public repository.
3.Customer Shopping Behavior & Sales Performance Dashboard
An end-to-end retail data analytics project that studies customer shopping behavior and sales performance across 50 US states, 4 product categories, and 25 products. The project uses Python for data cleaning and feature engineering, Oracle SQL for relational analysis, and Power BI for interactive reporting.
Project Overview
The project analyzes 3,900 retail transactions with reported total revenue of $233,081. It explores product and regional performance, discount usage, customer demographics, shipping preferences, and subscription behavior.

Business question: How can a retail business use customer shopping data to identify top-performing products and regions, improve discount decisions, and encourage repeat customers to subscribe?

Tools & Technologies
Python: pandas, Jupyter Notebook
Data modeling: Star Schema
BI & visualization: Microsoft Power BI
SQL concepts: Joins, GROUP BY, CTEs, views, ranking functions, and window functions
Repository Structure
customer-trends-data-analysis-SQL-Python-PowerBI/
├── data/
│   └── customer_shopping_behavior.csv
├── python/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
├── sql/
│   ├── 01_oracle_ddl_schema.sql
│   ├── 02_oracle_load_data.sql
│   ├── 03_oracle_analysis_queries.sql
│   ├── 04_oracle_views.sql
│   └── customer_behavior_sql_queries.sql
├── powerbi/
│   └── customer_behavior_dashboard.pbix
├── outputs/
│   └── data_quality_report.md
└── README.md

Project Workflow
1. Data Cleaning & Analysis with Python
The Jupyter Notebook performs data preparation and feature engineering:
Handles 37 missing review_rating values using the median rating of the corresponding product category.
Standardizes column names to snake_case.
Checks duplicate rows and negative purchase amounts.
Removes the redundant promo_code_used column.
- Removes the redundant promo_code_used column.
- Creates age groups and a numeric purchase-frequency feature.

2. Database Modeling & SQL Analysis
The SQL scripts create and populate an Oracle Star Schema consisting of:
- Fact table: FACT_SALES
- Dimension tables: DIM_CUSTOMER, DIM_PRODUCT, and DIM_REGION
- The analytical queries use joins, aggregations, CTEs, ranking functions such as RANK(), DENSE_RANK(), and ROW_NUMBER(), and window calculations. Additional SQL views are prepared for reporting.



3. Power BI Dashboard
The Power BI report includes KPI cards, interactive slicers, and charts for exploring:
Revenue and customer/order metrics
Product and category performance
State and regional performance
Seasonal sales trends
Customer age groups
Subscription status, gender, and shipping type


Reported KPIs
KPI	Reported Value
Total retail revenue	$233,081
Total transactions	3,900
Average order value	$59.76
Average review rating	3.75 / 5
Discount usage rate	43.00%

Key Business Insights
Subscription opportunity: The project reports that 27% (1,053) of customers are subscribed, while 2,518 repeat buyers with more than five orders remain unsubscribed.
Category performance: Clothing ($104,264) and Accessories ($74,200) together account for 76.6% of reported revenue.
Product performance: Blouse ($10,410) and Shirt ($10,332) are identified as leading products by sales
Discount usage: Hats and Sneakers have comparatively high discount usage in the analysis.
Customer and shipping trends: Young Adults (18–31) are reported as the highest-revenue age group, and Express Shipping customers have a higher average spend than Standard Shipping customers.
These findings are based on the analysis and figures documented in this project.


Getting Started
Requirements
- Python 3.x
- Jupyter Notebook
- Oracle Database and Oracle SQL Developer
- Microsoft Power BI Desktop


1. Get the project
   git clone <your-repository-url>
cd customer-trends-data-analysis-SQL-Python-PowerBI-main
2. Run the Python notebook
Install the Python packages used in the project:
pip install pandas sqlalchemy
Open python/Customer_Shopping_Behavior_Analysis.ipynb in Jupyter Notebook and run its cells.
Connect to your Oracle database in Oracle SQL Developer, then execute the scripts in this order:
3. Run the Oracle SQL scripts
Connect to your Oracle database in Oracle SQL Developer, then execute the scripts in this ord
1. sql/01_oracle_ddl_schema.sql
2. sql/02_oracle_load_data.sql
3. sql/03_oracle_analysis_queries.sql
4. sql/04_oracle_views.sql
   
4. Open the Power BI report
   Open powerbi/customer_behavior_dashboard.pbix in Microsoft Power BI Desktop. Configure or refresh the data connection if required by your local setup.



  4 ShopNest – Full-Stack MERN E-Commerce App
  ShopNest is a full-stack e-commerce application built with React, Node.js, Express, and MongoDB. It provides a shopping experience for customers and a separate admin area for managing products, orders, and users.
  Features
  Customer
  - Browse the product catalogue and view product details.
- Add products to the shopping cart.
- - Register and log in with user authentication.
- Manage a user profile and view order history.
- Proceed through checkout and place orders.
- Make payments through Razorpay integration.
- Receive order-confirmation emails when email settings are configured.
- Admin
- - Access the admin dashboard.
- Add, edit, and manage products.
- View and manage customer orders.
- View registered users.
- View sales and store analytics.
- Platform
- 
  JWT-based authentication.
  Role-based admin access.
  - MongoDB database with Mongoose models.
- Cloudinary integration for product image storage.
- Responsive React interface.
- Redux Toolkit for cart state management.
- 
  Tech Stack
  
  Layer	Technologies
Frontend	React 18, React Router, Redux Toolkit
Backend	Node.js, Express.js
Database	MongoDB, Mongoose
Authentication	JSON Web Token (JWT), bcryptjs
Image Storage	Cloudinary, Multer
Payments	Razorpay
Email	Nodemailer
Development	concurrently, nodemo

  Layer	Technologies
Frontend	React 18, React Router, Redux Toolkit
Backend	Node.js, Express.js
Database	MongoDB, Mongoose
Authentication	JSON Web Token (JWT), bcryptjs
Image Storage	Cloudinary, Multer
Payments	Razorpay
Email	Nodemailer
Development	concurrently, nodemo

  
   Project Structure
  shopnest-ecom-MERN/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── .env.example
│   ├── seed.js
│   └── server.js
├── frontend/
│   ├── public/
│   └── src/
│       ├── admin/
│       ├── components/
│       ├── context/
│       ├── pages/
│       └── redux/
├── package.json
└── README.md

Getting Started
  Prerequisites
  Install the following before running the project:
  Node.js and npm
  MongoDB (local installation or MongoDB Atlas account)
  A web browser
  Cloudinary, Razorpay, and Gmail credentials are required only for the corresponding external-service features.
  
1. Clone the repository
2. 
  git clone <your-repository-url>
cd shopnest-ecom-MERN-master
git clone <your-repository-url>
cd shopnest-ecom-MERN-master
2. Install dependencies
3. From the project root:
. npm install
cd backend
npm install
cd ../frontend
npm install
cd ..
  3. Configure environment variables
  Create a .env file inside the backend folder. Use backend/.env.example as the template:

  PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/shopnest
JWT_SECRET=replace_with_a_secure_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

GMAIL_USER=your_email@gmail.com
GMAIL_PASS=your_email_app_password

FRONTEND_URL=http://localhost:3000
NODE_ENV=development

Replace the example values with your own configuration. Do not upload .env or private credentials to GitHub.

4. Seed sample data (optional)
   To run the project's database seeding script:
   npm run seed
   This command runs backend/seed.js and adds the sample data configured by the project.
   5. Start the application
      From the root folder, run:
  npm run dev
The root development script starts the backend and frontend together. The backend uses port 5000; the React development server normally uses port 3000.
You can also start each part separately:
Backend terminal
cd backend
npm run dev
Frontend terminal
cd frontend
npm start
Open http://localhost:3000 in your browser.

Backend API Routes
The backend groups its API endpoints under these route prefixes:
Route Prefix	Purpose
/api/auth	User registration, login, and authentication
/api/products	Product operations
/api/orders	Customer and admin order operations
/api/payment	Razorpay order creation and payment verification
/api/analytics	Admin analytics



Production Build
To create the React production build:
cd frontend
npm run build
For production deployment, configure the backend environment variables, set NODE_ENV=production, and deploy the backend and frontend according to your hosting provider's instructions. The backend contains logic to serve the frontend build when running in production mode.

Security Notes
Use a strong, private JWT_SECRET.
Keep MongoDB, Cloudinary, Razorpay, and email credentials in environment variables.
Never commit .env files, API secrets, or real customer information.
Use Razorpay test credentials while testing payments.


Project Name: ShopNest – Full-Stack MERN E-Commerce App

jyotikushwaha


