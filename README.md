# isA Admin Platform

A modern, unified admin interface for managing AI agents, MCP tools, and AI models. Built with Next.js 14, TypeScript, and Tailwind CSS.

## Features

### 🎯 Unified Dashboard
- **Cross-system monitoring**: View stats from all three backend systems (Agents, MCP, Models)
- **Real-time charts**: Visualize system activity and performance metrics
- **Recent activity feed**: Track events across all systems

### 🤖 Agent Management
- **Agent overview**: View all active agents and their status
- **Workflow management**: Create and manage agent workflows
- **Tracing**: Monitor agent execution traces and performance
- **Playground**: Test agents with interactive interface

### 🔧 MCP Tools Management
- **Tool discovery**: Browse and manage MCP tools
- **Prompt management**: Organize and test prompts
- **Resource management**: Handle MCP resources and data
- **Tool execution**: Test tools directly from the interface

### 🧠 AI Models Management
- **Model catalog**: Browse available AI models
- **Deployment tracking**: Monitor model deployments
- **Training jobs**: Track model training progress
- **Evaluation**: Assess model performance

### 📊 Monitoring & Analytics
- **System health**: Monitor CPU, memory, disk usage
- **Log management**: Centralized logging across all systems
- **Performance metrics**: Track response times and throughput
- **Error tracking**: Identify and resolve issues quickly

## Tech Stack

- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS with custom design system
- **Icons**: Lucide React
- **Charts**: Recharts
- **State Management**: Zustand
- **HTTP Client**: Axios
- **Theme**: next-themes for dark/light mode
- **Notifications**: react-hot-toast

## Project Structure

```
isA_core_admin/
├── app/                    # Next.js app directory
│   ├── globals.css        # Global styles and Tailwind
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Main page
├── components/             # React components
│   ├── dashboard.tsx      # Main dashboard component
│   ├── sidebar.tsx        # Navigation sidebar
│   ├── topbar.tsx         # Top navigation bar
│   ├── providers.tsx      # Context providers
│   ├── dashboard-content.tsx # Page content router
│   └── pages/             # Page components
│       ├── dashboard-overview.tsx
│       ├── agents-page.tsx
│       ├── tools-page.tsx
│       ├── models-page.tsx
│       ├── playground-page.tsx
│       ├── logs-page.tsx
│       ├── monitoring-page.tsx
│       └── settings-page.tsx
├── lib/                   # Utility libraries
│   └── api.ts            # API service functions
├── public/               # Static assets
├── package.json          # Dependencies
├── tailwind.config.js    # Tailwind configuration
├── next.config.js        # Next.js configuration
└── tsconfig.json         # TypeScript configuration
```

## Backend Integration

The platform integrates with three separate backend systems:

### 1. Agents System (Port 8000)
- **Purpose**: AI agent management and execution
- **Key endpoints**: `/api/agents`, `/api/workflows`, `/api/traces`
- **Features**: Agent lifecycle, workflow orchestration, execution tracing

### 2. MCP System (Port 8001)
- **Purpose**: Model Context Protocol tools and resources
- **Key endpoints**: `/api/tools`, `/api/prompts`, `/api/resources`
- **Features**: Tool discovery, prompt management, resource handling

### 3. Models System (Port 8082)
- **Purpose**: AI model management and deployment
- **Key endpoints**: `/api/models`, `/api/deployments`, `/api/training`
- **Features**: Model catalog, deployment tracking, training management

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Three backend systems running on ports 8000, 8001, and 8082

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd isA_core_admin
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables** (optional)
   ```bash
   # Create .env.local file
   NEXT_PUBLIC_AGENTS_API=http://localhost:8000
   NEXT_PUBLIC_MCP_API=http://localhost:8001
   NEXT_PUBLIC_MODELS_API=http://localhost:8082
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Building for Production

```bash
# Build the application
npm run build

# Start the production server
npm start
```

## Deployment

### Vercel Deployment
The project is configured for easy deployment on Vercel:

1. **Connect your repository** to Vercel
2. **Set environment variables** in Vercel dashboard
3. **Deploy** - Vercel will automatically detect Next.js and build

### Environment Variables
```bash
# Backend API URLs
NEXT_PUBLIC_AGENTS_API=https://your-agents-api.com
NEXT_PUBLIC_MCP_API=https://your-mcp-api.com
NEXT_PUBLIC_MODELS_API=https://your-models-api.com
```

## API Integration

The platform uses axios to communicate with backend systems. API services are organized in `lib/api.ts`:

### Example Usage
```typescript
import { agentsApiService, mcpApiService, modelsApiService } from '@/lib/api'

// Fetch agents
const agents = await agentsApiService.getAgents()

// Execute MCP tool
const result = await mcpApiService.executeTool('file-reader', { path: '/data/file.txt' })

// Get model deployments
const deployments = await modelsApiService.getDeployments()
```

## Design System

The platform uses a custom design system inspired by modern admin interfaces:

### Color Palette
- **Primary**: Black/White (theme-aware)
- **Agent Colors**: Purple gradients (#667eea to #764ba2)
- **Status Colors**: Success (#22c55e), Warning (#f59e0b), Error (#ef4444)

### Components
- **Cards**: Rounded containers with subtle shadows
- **Buttons**: Consistent styling with hover states
- **Badges**: Status indicators and counters
- **Charts**: Recharts integration for data visualization

## Contributing

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/new-feature`
3. **Make your changes**
4. **Test thoroughly**
5. **Submit a pull request**

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation for common issues # isA_Admin
