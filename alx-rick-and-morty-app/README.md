# Rick and Morty GraphQL App with Error Boundary

A Next.js application for exploring the Rick and Morty GraphQL API with error boundary implementation.

## Features

- Next.js with TypeScript
- Apollo Client for GraphQL
- Tailwind CSS for styling
- Episode browsing with pagination
- Error Boundary for graceful error handling
- Responsive design

## Error Boundary Implementation

The application includes an ErrorBoundary component that:
- Catches JavaScript errors during rendering
- Displays a fallback UI when errors occur
- Provides error recovery with "Try again" functionality
- Logs errors to the console for debugging

## Setup

1. Install dependencies:
   \`\`\`bash
   npm install
   \`\`\`

2. Run the development server:
   \`\`\`bash
   npm run dev
   \`\`\`

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Testing Error Boundary

Click the "Throw Error" button in the test component to see the Error Boundary in action.

## Project Structure

- \`components/ErrorBoundary.tsx\` - Error boundary implementation
- \`components/ErrorTest.tsx\` - Test component for error boundary
- \`graphql/apolloClient.ts\` - Apollo Client configuration
- \`graphql/queries.ts\` - GraphQL queries
- \`interfaces/index.ts\` - TypeScript interfaces
- \`components/common/EpisodeCard.tsx\` - Episode card component
- \`pages/_app.tsx\` - App wrapper with error boundary
- \`pages/index.tsx\` - Home page with episodes and error test