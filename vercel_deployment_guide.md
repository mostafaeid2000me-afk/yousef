# Youssef Fashion Hub - Vercel Deployment Guide

To deploy this project to Vercel, follow these steps:

### 1. Prerequisites
- A Vercel account (vercel.com).
- GitHub, GitLab, or Bitbucket account linked to Vercel.

### 2. Environment Variables
Ensure you set the following environment variables in your Vercel project settings:
- `STRIPE_SECRET_KEY`: Your Stripe secret key for payments.
- `MONGODB_URI` or `SUPABASE_URL`: Your database connection string.
- `CLOUDINARY_URL`: For image storage integration.

### 3. Deployment Steps
1. Push your code to a repository.
2. Import the project in Vercel.
3. Vercel will automatically detect the Next.js/React framework.
4. Add the environment variables.
5. Click **Deploy**.

### 4. Vercel Configuration (vercel.json)
The project includes a `vercel.json` configuration for optimized routing and headers.

```json
{
  "version": 2,
  "framework": "nextjs",
  "regions": ["cle1"],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    }
  ]
}
```
