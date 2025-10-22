# Mak.AI - AI-Powered Meeting Platform

A modern, full-stack application for creating and managing AI-powered video meetings with intelligent agents. Built with Next.js, featuring real-time video calls, AI agent integration, and automated meeting summarization.

## 🚀 Features

### Core Functionality

- **AI Agent Management**: Create and configure AI agents with custom instructions
- **Video Meetings**: Real-time video calls powered by Stream Video SDK
- **Meeting Management**: Schedule, join, and track meeting status
- **Automated Summarization**: AI-powered meeting transcript analysis and summarization
- **Real-time Transcription**: Live transcription during meetings
- **Recording & Playback**: Automatic meeting recording with playback capabilities

### Technical Features

- **Modern UI**: Built with Radix UI components and Tailwind CSS
- **Type Safety**: Full TypeScript implementation with tRPC for type-safe APIs
- **Authentication**: Secure user authentication with Better Auth
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Background Jobs**: Inngest for handling async tasks like meeting processing
- **Real-time Updates**: Live status updates and notifications

## 🛠️ Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **UI Components**: Radix UI, Tailwind CSS, Lucide Icons
- **Backend**: Next.js API Routes, tRPC
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Better Auth
- **Video**: Stream Video SDK
- **AI Integration**: OpenAI API with Inngest Agent Kit
- **Background Jobs**: Inngest
- **State Management**: TanStack Query
- **Forms**: React Hook Form with Zod validation

## 📋 Prerequisites

- Node.js 18+
- PostgreSQL database
- OpenAI API key
- Stream.io account (for video functionality)
- Inngest account (for background jobs)

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/prashantmaya/nextjs-automated-meeting-assistant.git
cd makai
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

Create a `.env.local` file in the root directory:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/makai"

# Authentication
BETTER_AUTH_SECRET="your-secret-key"
BETTER_AUTH_URL="http://localhost:3000"

# OpenAI
NEXT_PUBLIC_OPEN_AI_API_KEY="your-openai-api-key"

# Stream.io
NEXT_PUBLIC_STREAM_API_KEY="your-stream-api-key"
STREAM_SECRET_KEY="your-stream-secret"

# Inngest
INNGEST_EVENT_KEY="your-inngest-event-key"
INNGEST_SIGNING_KEY="your-inngest-signing-key"
```

### 4. Database Setup

```bash
# Generate database migrations
npm run db:generate

# Run migrations
npm run db:migrate

# Or push schema directly (for development)
npm run db:push
```

### 5. Development Server

```bash
# Start the main application
npm run dev

# Start Inngest dev server (in another terminal)
npm run dev:inngest

# Start webhook tunnel (for Stream.io webhooks)
npm run dev:webhook
```

The application will be available at `http://localhost:3000`.

## 📁 Project Structure

```
src/
├── app/                    # Next.js app router
│   ├── (auth)/            # Authentication pages
│   ├── (dashboard)/       # Dashboard pages
│   ├── call/              # Video call pages
│   └── api/               # API routes
├── components/            # Reusable UI components
├── db/                    # Database schema and connection
├── hooks/                 # Custom React hooks
├── lib/                   # Utility libraries
├── modules/               # Feature-based modules
│   ├── agents/            # AI agent management
│   ├── meetings/          # Meeting management
│   ├── auth/              # Authentication
│   ├── call/              # Video calling
│   └── dashboard/         # Dashboard components
├── trpc/                  # tRPC configuration
└── inngest/               # Background job functions
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run db:generate` - Generate database migrations
- `npm run db:migrate` - Run database migrations
- `npm run db:push` - Push schema to database
- `npm run db:studio` - Open Drizzle Studio
- `npm run dev:inngest` - Start Inngest dev server
- `npm run dev:webhook` - Start webhook tunnel

## 🎯 Key Features Explained

### AI Agent System

- Create custom AI agents with specific instructions
- Agents can participate in video meetings
- Real-time AI responses during meetings

### Meeting Management

- Schedule meetings with AI agents
- Real-time video calling with Stream Video
- Automatic transcription and recording
- AI-powered meeting summarization

### Background Processing

- Inngest handles async tasks like:
  - Meeting transcript processing
  - AI summarization
  - Status updates

## 🚀 Deployment

### Vercel (Recommended)

1. Connect your GitHub repository to Vercel
2. Set up environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Other Platforms

The application can be deployed to any platform that supports Next.js:

- Railway
- Render
- DigitalOcean App Platform
- AWS Amplify

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - React framework
- [Stream.io](https://stream.io/) - Video calling infrastructure
- [Inngest](https://inngest.com/) - Background job processing
- [Better Auth](https://better-auth.com/) - Authentication
- [Drizzle ORM](https://orm.drizzle.team/) - Type-safe database operations
- [Radix UI](https://www.radix-ui.com/) - Accessible UI components
