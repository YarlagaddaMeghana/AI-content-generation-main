# XWriter - AI Content Generation Platform

This is a [Next.js](https://nextjs.org) project that helps you create professional content for blogs, social media, and YouTube using Google's Gemini AI.

## Features

- 🚀 AI-powered content generation for multiple platforms
- 📝 Support for blogs, Twitter, LinkedIn, Facebook, and YouTube
- 🎨 Multiple tone options (professional, casual, friendly, formal)
- 📊 Sentiment analysis
- ✨ Content optimization
- 🔄 Real-time content generation

## Getting Started

### Prerequisites

- Node.js 18+ installed
- A Google Gemini API key ([Get one here](https://makersuite.google.com/app/apikey))

### Installation

1. Clone the repository
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the root directory and add your API keys:

```env
NEXT_PUBLIC_GEMINI_API_KEY=your_gemini_api_key_here
NEXT_PUBLIC_NEWS_API_KEY=your_news_api_key_here
```

4. Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

5. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## API Usage & Limits

### Gemini API Free Tier

The free tier of Google's Gemini API has the following limits:

- **200 requests per day** per project per model
- Rate limit resets every 24 hours

### Common Issues & Solutions

#### 1. "API quota exceeded" Error (429)

**Problem:** You've reached the daily limit of 200 requests.

**Solutions:**

- Wait 24 hours for the quota to reset
- Monitor your usage at [Google AI Studio](https://ai.google.dev/usage?tab=rate-limit)
- Upgrade to a paid plan for higher limits
- Use caching to reduce API calls

#### 2. YouTube Studio Works But Homepage Doesn't

This typically happens because YouTube Studio might be using a different API endpoint or caching mechanism. The main content generation form uses the same Gemini API and is subject to the same quota limits.

**Solution:** If you've exceeded your quota, both features will stop working until the quota resets.

#### 3. Reducing API Calls

To minimize API usage:

- Generate content in batches
- Use the optimize feature sparingly
- Save generated content locally before generating new content
- Consider implementing client-side caching

### Error Handling

The application now includes:

- User-friendly error messages for quota exceeded errors
- Automatic retry with exponential backoff for transient errors
- Detailed error logging in the console
- Visual error notifications in the UI

## Learn More

To learn more about Next.js and the technologies used:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Google Gemini API Documentation](https://ai.google.dev/docs) - learn about the Gemini API
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
"# AI-content-generation"
