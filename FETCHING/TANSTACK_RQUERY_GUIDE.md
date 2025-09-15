# API Fetching Guide - Adding New Endpoints

This guide explains how to add new API endpoints and fetching logic to your React application using TanStack Query. Follow these steps whenever you need to integrate a new API endpoint.

## Overview

Your application uses:
- **TanStack Query** for data fetching and caching
- **Custom hooks** for each API endpoint
- **TypeScript interfaces** for type safety
- **Environment variables** for API configuration

## Step-by-Step Process

### 1. Add the New Endpoint to Configuration

**File:** `lib/config.ts`

Add your new endpoint to the `endpoints` object:

```typescript
export const API_CONFIG = {
  baseUrl: process.env.NEXT_PUBLIC_API_BASE_URL || 'http://localhost:3001',
  endpoints: {
    documents: '/api/documents',
    news: '/api/news',           // ✅ Add new endpoint here
    activities: '/api/activities', // ✅ Add new endpoint here
    // Add more endpoints as needed
  }
}
```

**Why this step:** Centralizes all API endpoints in one place. When URLs change, you only need to update one file.

### 2. Define TypeScript Interfaces

Create interfaces that match your database structure and UI needs.

**Example for News API:**

```typescript
// Raw data from your database/API
export interface NewsFromDB {
  id: number
  title: string
  content: string
  date: string
  category: string
  author: string
}

// Processed data for your UI (if transformation is needed)
export interface NewsItem {
  id: number
  title: string
  content: string
  date: string
  category: string
  author: string
  excerpt: string // Derived from content
}
```

**Why define interfaces:** Type safety prevents runtime errors and provides better IDE support with autocomplete.

### 3. Create the Custom Hook

**File:** `hooks/useNews.ts` (example)

```typescript
import { useQuery } from '@tanstack/react-query'
import { getApiUrl } from '@/lib/config'

// Import your interfaces here
export interface NewsFromDB {
  id: number
  title: string
  content: string
  date: string
  category: string
  author: string
}

export interface NewsItem {
  id: number
  title: string
  content: string
  date: string
  category: string
  author: string
  excerpt: string
}

const fetchNews = async (): Promise<NewsItem[]> => {
  console.log('🚀 Starting fetch to:', getApiUrl('news'))
  
  try {
    const response = await fetch(getApiUrl('news'))
    console.log('📡 Response status:', response.status)
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }
    
    const newsFromDB: NewsFromDB[] = await response.json()
    console.log('📄 Raw data from API:', newsFromDB)
    
    // Transform data if needed
    const transformedNews = newsFromDB.map(item => ({
      ...item,
      excerpt: item.content.substring(0, 150) + '...' // Create excerpt
    }))
    
    console.log('🔄 Transformed data:', transformedNews)
    return transformedNews
  } catch (error) {
    console.error('❌ Fetch error:', error)
    throw error
  }
}

export const useNews = () => {
  return useQuery({
    queryKey: ['news'],
    queryFn: fetchNews,
    staleTime: 5 * 60 * 1000, // Data is fresh for 5 minutes
  })
}

// Optional: Hook for single news item
export const useNewsItem = (id: number) => {
  return useQuery({
    queryKey: ['news', id],
    queryFn: () => fetchSingleNews(id),
    staleTime: 5 * 60 * 1000,
  })
}

const fetchSingleNews = async (id: number): Promise<NewsItem> => {
  const response = await fetch(`${getApiUrl('news')}/${id}`)
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`)
  }
  return response.json()
}
```

**Key patterns to follow:**
- Always use `getApiUrl()` for consistent URL building
- Add console logs for debugging
- Handle errors properly with try/catch
- Use descriptive query keys (helps with caching)
- Set appropriate `staleTime` based on how often data changes

### 4. Use the Hook in Your Component

**File:** `app/news/page.tsx` (example)

```tsx
'use client'
import { Navigation } from "@/components/navigation"
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card"
import { Badge } from "@/components/ui/badge"
import { useNews } from "@/hooks/useNews"

export default function NewsPage() {
  const { data: newsItems, isLoading, error } = useNews()

  // Loading state
  if (isLoading) {
    return (
      <div className="min-h-screen bg-background">
        <Navigation />
        <main className="py-12 lg:py-16">
          <div className="container mx-auto px-4 sm:px-6 lg:px-8">
            <div className="text-center">
              <p className="text-lg text-muted-foreground">Indlæser nyheder...</p>
            </div>
          </div>
        </main>
      </div>
    )
  }

  // Error state
  if (error) {
    return (
      <div className="min-h-screen bg-background">
        <Navigation />
        <main className="py-12 lg:py-16">
          <div className="container mx-auto px-4 sm:px-6 lg:px-8">
            <div className="text-center">
              <p className="text-lg text-red-600">Fejl ved indlæsning af nyheder</p>
              <p className="text-sm text-muted-foreground mt-2">
                {error instanceof Error ? error.message : 'Unknown error'}
              </p>
            </div>
          </div>
        </main>
      </div>
    )
  }

  return (
    <div className="min-h-screen bg-background">
      <Navigation />
      <main className="py-12 lg:py-16">
        <div className="container mx-auto px-4 sm:px-6 lg:px-8">
          <div className="text-center mb-12">
            <h1 className="text-3xl lg:text-4xl font-bold text-foreground mb-4">Nyheder</h1>
            <p className="text-lg text-muted-foreground max-w-2xl mx-auto leading-relaxed">
              Seneste nyheder fra sommerhusforeningen
            </p>
          </div>

          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            {newsItems?.map((item) => (
              <Card key={item.id} className="hover:shadow-lg transition-shadow">
                <CardHeader>
                  <div className="flex items-start justify-between">
                    <CardTitle className="text-lg">{item.title}</CardTitle>
                    <Badge variant="secondary">{item.category}</Badge>
                  </div>
                  <CardDescription>{item.excerpt}</CardDescription>
                </CardHeader>
                <CardContent>
                  <div className="flex items-center justify-between text-sm text-muted-foreground">
                    <span>{item.author}</span>
                    <span>{new Date(item.date).toLocaleDateString("da-DK")}</span>
                  </div>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </main>
    </div>
  )
}
```

**Component patterns to follow:**
- Always add `'use client'` directive
- Handle loading, error, and success states
- Use optional chaining (`newsItems?.map`) to prevent crashes
- Provide meaningful loading and error messages
- Show error details for debugging

## Advanced Patterns

### Data Transformation

When your database structure doesn't match your UI needs:

```typescript
const transformData = (rawData: RawType[]): UIType[] => {
  return rawData.map(item => ({
    ...item,
    // Add computed fields
    displayName: `${item.firstName} ${item.lastName}`,
    // Format dates
    formattedDate: new Date(item.date).toLocaleDateString('da-DK'),
    // Create derived properties
    isActive: item.status === 'active',
  }))
}
```

### Query Options

Customize TanStack Query behavior based on your needs:

```typescript
export const useNews = () => {
  return useQuery({
    queryKey: ['news'],
    queryFn: fetchNews,
    staleTime: 5 * 60 * 1000,        // 5 minutes
    cacheTime: 10 * 60 * 1000,       // 10 minutes
    refetchOnWindowFocus: false,      // Don't refetch when window gains focus
    retry: 3,                         // Retry failed requests 3 times
    retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
  })
}
```

### Parameterized Queries

For endpoints that require parameters:

```typescript
export const useNewsCategory = (category: string) => {
  return useQuery({
    queryKey: ['news', 'category', category],
    queryFn: () => fetchNewsByCategory(category),
    enabled: !!category, // Only run query if category is provided
  })
}

const fetchNewsByCategory = async (category: string): Promise<NewsItem[]> => {
  const url = `${getApiUrl('news')}?category=${encodeURIComponent(category)}`
  const response = await fetch(url)
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`)
  }
  return response.json()
}
```

## Environment Configuration

### Development vs Production

Your API endpoints automatically adapt based on environment variables:

**Development (`.env.local`):**
```bash
NEXT_PUBLIC_API_BASE_URL=http://localhost:3001
```

**Production (`.env.production` or hosting platform):**
```bash
NEXT_PUBLIC_API_BASE_URL=https://api.yourdomain.com
```

**Deployment:** No code changes needed - just update environment variables on your hosting platform.

## Testing Your Implementation

### 1. Test API Endpoint Directly
```bash
curl http://localhost:3001/api/your-new-endpoint
```

### 2. Check Browser Console
Look for your console.log messages:
- 🚀 Starting fetch
- 📡 Response status
- 📄 Raw data
- 🔄 Transformed data
- ❌ Any errors

### 3. Network Tab
Check browser DevTools > Network tab to see:
- Request URL
- Response status
- Response data
- Any CORS errors

## Common Issues and Solutions

### CORS Errors
```
Access to fetch at 'http://localhost:3001/api/...' from origin 'http://localhost:3000' has been blocked by CORS policy
```

**Solution:** Add CORS headers to your API server or use Next.js API routes as a proxy.

### TypeScript Errors
```
Property 'xyz' does not exist on type...
```

**Solution:** Update your TypeScript interfaces to match the actual API response.

### Infinite Loading
- Check if your API server is running
- Verify the endpoint URL in network tab
- Check for JavaScript errors in console

### Data Not Updating
- Check `staleTime` setting in your query
- Use React Query DevTools for debugging
- Verify cache keys are unique for different data

## Checklist for Adding New Endpoints

- [ ] Add endpoint to `lib/config.ts`
- [ ] Create TypeScript interfaces
- [ ] Create custom hook in `hooks/useYourData.ts`
- [ ] Add console logging for debugging
- [ ] Handle loading, error, and success states in component
- [ ] Test API endpoint directly with curl
- [ ] Test in browser and check console/network tabs
- [ ] Update environment variables for production
- [ ] Remove debug console.logs before production deployment

## Best Practices

1. **Consistent Naming:** Use descriptive names for hooks, interfaces, and query keys
2. **Error Handling:** Always handle loading and error states gracefully
3. **Type Safety:** Define proper TypeScript interfaces for all data
4. **Debugging:** Add console logs during development, remove for production
5. **Performance:** Set appropriate `staleTime` based on how often data changes
6. **Caching:** Use descriptive query keys that include parameters
7. **Environment Agnostic:** Always use `getApiUrl()` instead of hardcoded URLs

This guide provides everything you need to add new API endpoints to your application. Follow these patterns consistently for maintainable and reliable code.
