# 🚀 Nexus Picks - Futuristic Affiliate Store

## ✅ Setup Status

Your app is **almost ready**! The frontend and admin panel are built, but we need to create the database table.

## 📋 Final Step: Create Supabase Table

### Go to your Supabase Dashboard:
1. Visit: **https://thkweobbhlkzhjiwkwhx.supabase.co**
2. Navigate to: **SQL Editor** (in the left sidebar)
3. Click **"New Query"**
4. Copy and paste the following SQL:

```sql
-- Create products table
CREATE TABLE products (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  title TEXT NOT NULL,
  description TEXT,
  price TEXT NOT NULL,
  image_url TEXT,
  amazon_link TEXT NOT NULL,
  category TEXT NOT NULL
);

-- Enable Row Level Security
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

-- Create policy to allow all operations (for simplicity)
CREATE POLICY "Allow all operations on products" ON products
  FOR ALL
  USING (true)
  WITH CHECK (true);

-- Create indexes for better performance
CREATE INDEX idx_products_category ON products(category);
CREATE INDEX idx_products_created_at ON products(created_at DESC);
```

5. Click **"Run"** or press `Ctrl+Enter`
6. You should see: "Success. No rows returned"

## 🎨 What You've Got

### Main Store (`/`)
- **Hero Section**: Futuristic banner with the slogan "Curating the Future of Fitness & Decor"
- **Global Search**: Real-time search bar that filters products instantly
- **Category Filters**: Filter by Fitness, Home Decor, Tech, Gadgets
- **Product Grid**: Glassmorphism cards with:
  - Product images
  - Title, description, and price
  - Glowing "Buy on Amazon" buttons that open affiliate links in new tabs
  - Hover effects with glow and lift animations
- **Real-time Updates**: Products automatically appear when added via admin panel

### Admin Panel (`/admin-panel`)
- **Password Protected**: Login with password `Anvesh@09`
- **Product Management**:
  - ✅ Add new products
  - ✏️ Edit existing products
  - 🗑️ Delete products
- **Form Fields**:
  - Title (required)
  - Description (optional)
  - Price (required)
  - Category dropdown (Fitness, Home Decor, Tech, Gadgets)
  - Image URL (optional)
  - Amazon Affiliate Link (required)
- **Real-time Sync**: Changes instantly reflect on the main store

### Design Features
- 🌌 **Deep space dark theme** with neon accents (cyan, magenta, purple)
- ✨ **Glassmorphism effects** on cards and navigation
- 🎭 **Smooth animations** powered by Framer Motion
- 📱 **Fully responsive** - looks amazing on all devices
- 🔄 **Real-time updates** via Supabase subscriptions

## 🎯 How to Use

1. **Create the table** using the SQL above
2. **Visit your app**: http://localhost:3000 or https://nexus-picks.preview.emergentagent.com
3. **Access admin panel**: Click the small dots (`··`) in the footer, or go directly to `/admin-panel`
4. **Login**: Use password `Anvesh@09`
5. **Add products**: Fill in product details including Amazon affiliate links
6. **Watch magic happen**: Products appear instantly on the main page!

## 🔧 Technical Stack

- **Framework**: Next.js 14 (App Router)
- **Database**: Supabase (PostgreSQL with real-time subscriptions)
- **Styling**: Tailwind CSS + shadcn/ui components
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Typography**: Inter font

## 🎨 Color Palette

- Background: `slate-950` to `slate-900`
- Primary Accent: Cyan (`#06b6d4`)
- Secondary Accent: Purple (`#a855f7`)
- Tertiary Accent: Magenta/Pink (`#ec4899`)
- Text: White with various opacities

## 📝 Environment Variables

Already configured in `/app/.env`:
```
NEXT_PUBLIC_SUPABASE_URL=https://thkweobbhlkzhjiwkwhx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=sb_publishable_rcjxfwEcxQPkYEeyOshvkg_rmMdMVWK
ADMIN_PASSWORD=Anvesh@09
```

## 🚦 Start Using

Once you create the table, your app is ready! Start adding products and building your affiliate store empire! 💎
