# Netlify Deployment Instructions for Video Editor Portfolio

## Prerequisites

1. Create a GitHub account if you don't have one already: https://github.com/join
2. Create a Netlify account: https://app.netlify.com/signup (you can sign up with your GitHub account)

## Step 1: Create a GitHub Repository

1. Go to GitHub: https://github.com
2. Click the "+" icon in the top right corner and select "New repository"
3. Name your repository (e.g., "video-editor-portfolio")
4. Make the repository public
5. Click "Create repository"

## Step 2: Upload Your Website Files to GitHub

### Option 1: Using GitHub Desktop
1. Download and install GitHub Desktop: https://desktop.github.com/
2. Clone your new repository to your computer
3. Copy all your website files into the repository folder
4. Commit the changes and push to GitHub

### Option 2: Using Git Command Line
1. Install Git if you don't have it: https://git-scm.com/downloads
2. Open a terminal/command prompt
3. Navigate to your website folder:
   ```
   cd C:\Users\AdemYurii\VideoEditorPortfolio
   ```
4. Initialize a Git repository:
   ```
   git init
   ```
5. Add your repository as a remote:
   ```
   git remote add origin https://github.com/yourusername/video-editor-portfolio.git
   ```
6. Add all files:
   ```
   git add .
   ```
7. Commit your files:
   ```
   git commit -m "Initial commit"
   ```
8. Push to GitHub:
   ```
   git push -u origin master
   ```

## Step 3: Deploy to Netlify

1. Go to Netlify: https://app.netlify.com/
2. Click "New site from Git"
3. Select "GitHub" as your Git provider
4. Authorize Netlify to access your GitHub account if prompted
5. Select your "video-editor-portfolio" repository
6. In the deploy settings:
   - Build command: (leave blank, as this is a static site with no build process)
   - Publish directory: (leave blank or enter "/" to use the root directory)
7. Click "Deploy site"

## Step 4: Configure Your Domain (Optional)

### Using a Custom Domain
1. From your Netlify site dashboard, click "Domain settings"
2. Click "Add custom domain"
3. Enter your domain name and follow the instructions to set it up
4. You'll need to update your DNS settings with your domain registrar

### Using Netlify's Free Subdomain
Netlify automatically provides a free subdomain (e.g., your-site-name.netlify.app). You can customize this subdomain:
1. From your site dashboard, go to "Site settings"
2. Click "Change site name" and enter your preferred name

## Step 5: Updating Your Site

Whenever you want to update your website:
1. Make changes to your local files
2. Commit and push the changes to GitHub
3. Netlify will automatically detect the changes and redeploy your site

## Useful Netlify Features

1. **Form Handling**: Update your contact form to use Netlify's form handling:
   ```html
   <form name="contact" method="POST" data-netlify="true">
   ```

2. **Deploy Previews**: Netlify creates preview deployments for pull requests

3. **Continuous Deployment**: Your site automatically rebuilds when you push to GitHub

4. **Environment Variables**: Set environment variables in Site settings > Build & deploy > Environment

5. **Functions**: Add serverless functions if you need backend functionality

## Getting Help

- Netlify Documentation: https://docs.netlify.com/
- Netlify Support: https://www.netlify.com/support/
- Netlify Community Forum: https://community.netlify.com/
