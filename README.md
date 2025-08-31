# Netflix Clone with Community Features

A modern Netflix clone built with Next.js, TypeScript, and Tailwind CSS, featuring a community posting system where users can share thoughts about movies and shows.

## Features

### 🎬 Netflix-Style Interface
- **Hero Section**: Featured movie with play and info buttons
- **Movie Rows**: Horizontal scrolling movie categories (Trending, Popular, New Releases, etc.)
- **Hover Effects**: Netflix-style card hover animations with play, add, and like buttons
- **Responsive Design**: Works on desktop and mobile devices

### 💬 Community Features
- **Create Posts**: Share thoughts about movies, shows, or anything Netflix-related
- **Like Posts**: Like posts from other community members
- **Comment System**: Add comments to posts with real-time updates
- **User Profiles**: Simple user identification with initials

### 🎨 Modern UI/UX
- **Netflix Branding**: Authentic Netflix colors and styling
- **Smooth Animations**: Framer Motion animations throughout the app
- **Dark Theme**: Netflix-style dark interface
- **Interactive Elements**: Hover effects, transitions, and micro-interactions

## Tech Stack

- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Zustand
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Forms**: React Hook Form

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd netflix-clone
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Project Structure

```
netflix-clone/
├── app/
│   ├── globals.css          # Global styles and Tailwind imports
│   ├── layout.tsx           # Root layout component
│   └── page.tsx             # Main homepage
├── components/
│   ├── MovieRow.tsx         # Horizontal movie row component
│   ├── PostForm.tsx         # Create post modal form
│   └── PostList.tsx         # Community posts display
├── lib/
│   └── store.ts             # Zustand state management
├── public/                  # Static assets
└── package.json             # Dependencies and scripts
```

## Usage

### Browsing Movies
1. Navigate to the "Browse" tab (default)
2. Scroll through different movie categories
3. Hover over movie cards to see additional options
4. Click play, add to list, or like buttons

### Community Features
1. Click the "Community" tab
2. Click "Create Post" to share your thoughts
3. Fill in your name, post title, and content
4. Like posts by clicking the heart icon
5. Add comments to posts using the comment section

## Customization

### Adding New Movies
Edit the `movies` array in `lib/store.ts` to add new movies:

```typescript
{
  id: 'unique-id',
  title: 'Movie Title',
  description: 'Movie description...',
  imageUrl: 'https://via.placeholder.com/300x450/000000/FFFFFF?text=Movie+Title',
  rating: 4.5,
  genre: ['Action', 'Drama'],
  year: 2023
}
```

### Styling
- Modify `tailwind.config.js` to customize colors and theme
- Update `app/globals.css` for custom CSS classes
- Netflix brand colors are defined in the Tailwind config

## Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy automatically

### Other Platforms
The app can be deployed to any platform that supports Next.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is for educational purposes. Netflix is a registered trademark of Netflix, Inc.

## Acknowledgments

- Netflix for the original design inspiration
- Next.js team for the amazing framework
- Tailwind CSS for the utility-first styling
- Framer Motion for smooth animations
