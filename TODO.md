# Deployment Steps for Social Media Django App

## Prerequisites
- Cloudinary account with API keys
- GitHub account
- Render account (free tier available)

## Step 1: Configure Environment Variables
Add the following to your `.env` file (replace with your actual values):
```
SECRET_KEY=your_django_secret_key_here
DEBUG=False
ALLOWED_HOSTS=.onrender.com
CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

## Step 2: Set Up Git Repository
```bash
git init
git add .
git commit -m "Initial commit of social media Django app"
```

## Step 3: Create GitHub Repository
1. Go to GitHub.com
2. Create a new repository
3. Push your code:
```bash
git remote add origin https://github.com/yourusername/yourrepo.git
git push -u origin main
```

## Step 4: Deploy on Render
1. Go to Render.com and sign up/login
2. Click "New +" and select "Web Service"
3. Connect your GitHub repository
4. Configure the service:
   - **Name**: Choose a name for your app
   - **Environment**: Python 3
   - **Build Command**: `pip install -r requirements.txt && python manage.py collectstatic --noinput`
   - **Start Command**: `gunicorn socialmedia_project.wsgi:application --bind 0.0.0.0:$PORT`
5. Add Environment Variables in Render dashboard:
   - `SECRET_KEY`: Your Django secret key
   - `DEBUG`: False
   - `ALLOWED_HOSTS`: .onrender.com
   - `CLOUD_NAME`: Your Cloudinary cloud name
   - `CLOUDINARY_API_KEY`: Your Cloudinary API key
   - `CLOUDINARY_API_SECRET`: Your Cloudinary API secret
   - `DATABASE_URL`: (This will be auto-set by Render for PostgreSQL)
6. Click "Create Web Service"

## Step 5: Test the Deployment
1. Once deployed, visit your Render URL
2. Try uploading images in posts and profiles
3. Check if images are stored in Cloudinary dashboard

## Notes
- The app uses PostgreSQL on Render (automatically configured)
- Static files are served via WhiteNoise
- Media files (images/videos) are uploaded to Cloudinary in production
- Email verification is disabled for simplicity (can be enabled later with SMTP)

## Troubleshooting
- If images don't upload, check Cloudinary credentials in Render environment variables
- Check Render logs for any errors
- Ensure all requirements are installed correctly
