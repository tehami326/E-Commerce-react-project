# E-COMMERCE SHOE STORE WITH ADVANCED FILTERING

A fully functional e-commerce shoe store application built with React.js, featuring real-time search, multi-criteria filtering, and a responsive product display system.

## Overview

This project demonstrates a complete e-commerce filtering system where users can browse, search, and filter shoes by multiple criteria including category, price range, color, and brand. The application features 28 products across 4 categories from popular brands like Nike, Adidas, Puma, and Vans.

## Features

### Search & Filter System
- **Real-time Search**: Instant product filtering as you type
- **Category Filtering**: Sneakers, Flats, Sandals, Heels
- **Price Range Filtering**: $0-$50, $50-$100, $100-$150, Over $150
- **Color Filtering**: Black, Blue, Red, Green, White
- **Brand Filtering**: Nike, Adidas, Puma, Vans
- **Multi-criteria Filtering**: Combine multiple filters simultaneously

### User Interface
- **Responsive Grid Layout**: Dynamic product card arrangement
- **Fixed Sidebar**: Always-accessible filter controls
- **Navigation Bar**: Search input with user action icons
- **Product Cards**: Detailed product information with images
- **Recommended Section**: Quick access to brand filters

### Product Display
- High-quality product images
- Star ratings and review counts
- Original and discounted prices
- Shopping bag icon for purchases
- Hover effects and smooth transitions

## Project Structure

```
ecommerce-shoe-store/
├── src/
│   ├── components/
│   │   ├── Products/
│   │   │   ├── Product.jsx
│   │   │   └── Product.css
│   │   ├── Button.jsx
│   │   ├── Card.jsx
│   │   └── Input.jsx
│   ├── Navigation/
│   │   ├── Nav.jsx
│   │   └── Nav.css
│   ├── Recommended/
│   │   ├── Recommended.jsx
│   │   └── Recommended.css
│   ├── Sidebar/
│   │   ├── Sidebar.jsx
│   │   ├── Sidebar.css
│   │   ├── Category/
│   │   │   ├── Category.jsx
│   │   │   └── Category.css
│   │   ├── Colors/
│   │   │   ├── Colors.jsx
│   │   │   └── Colors.css
│   │   └── Price/
│   │       ├── Price.jsx
│   │       └── Price.css
│   ├── db/
│   │   └── Data.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
└── package.json
```

## Component Architecture

### App.jsx - Main Application Logic
The central component managing all state and filtering logic:
- **State Management**: Query string and selected category
- **Filter Logic**: Combines search and category filters
- **Data Flow**: Props distribution to child components

```jsx
const [selectedCategory, setSelectedCategory] = useState(null);
const [query, setQuery] = useState("");

function filteredData(products, selected, query) {
  // Multi-criteria filtering logic
}
```

### Navigation Components

#### Nav.jsx
- Search input with real-time filtering
- User action icons (Heart, Cart, User)
- Controlled input component

#### Sidebar.jsx
- Fixed position sidebar with filter sections
- Category, Price, and Color filter groups
- Scrollable container for filter options

#### Recommended.jsx
- Brand filter buttons
- Quick access to popular brands
- Horizontal button layout

### Display Components

#### Product.jsx
- Product grid container
- Responsive flexbox layout
- Dynamic product rendering

#### Card.jsx
- Individual product card
- Image, title, rating, price display
- Shopping bag icon integration
- Hover effects

#### Input.jsx
- Reusable radio input component
- Custom checkmark styling
- Color-coded indicators for color filters

#### Button.jsx
- Reusable button component
- Event handler integration
- Consistent styling across filters

### Data Management

#### Data.js
- 28 pre-defined shoe products
- Complete product information:
  - Images (Amazon CDN URLs)
  - Title and description
  - Star ratings with React Icons
  - Price information (original and discounted)
  - Company/brand
  - Color category
  - Product category

## Technologies Used

### Core Technologies
- **React.js**: Component-based UI library
- **React Hooks**: useState for state management
- **JavaScript ES6+**: Modern JavaScript features

### UI & Styling
- **CSS3**: Custom styling with Flexbox and Grid
- **React Icons**: FaStar, FaShoppingBag, FiHeart, AiOutline icons
- **Responsive Design**: Mobile-friendly layouts

### Development Tools
- **Vite**: Fast build tool and development server
- **React DOM**: DOM rendering

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager

### Installation Steps

```bash
# Clone the repository
git clone <repository-url>
cd ecommerce-shoe-store

# Install dependencies
npm install

# Install React Icons
npm install react-icons

# Start development server
npm run dev
```

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
```

## Key Features Explained

### 1. Real-Time Search
The search functionality filters products by title as you type:
```jsx
const filteredItems = products.filter(
  (product) => product.title.toLowerCase().indexOf(query.toLowerCase()) !== -1
);
```

### 2. Multi-Criteria Filtering
Products can be filtered by multiple attributes simultaneously:
```jsx
filteredProducts = filteredProducts.filter(
  ({ category, color, company, newPrice, title }) =>
    category === selected ||
    color === selected ||
    company === selected ||
    newPrice === selected ||
    title === selected
);
```

### 3. Radio Button Groups
Custom-styled radio buttons with three name groups:
- `test`: Category selection
- `test1`: Color selection
- `test2`: Price selection

### 4. Fixed Sidebar Navigation
The sidebar remains fixed during scrolling:
```css
.sidebar {
  position: fixed;
  height: 100%;
  overflow-y: auto;
}
```

### 5. Dynamic Product Rendering
Products are mapped to Card components with unique keys:
```jsx
return filteredProducts.map(({ img, title, star, reviews, prevPrice, newPrice }) => (
  <Card key={Math.random()} {...props} />
));
```

## Styling Highlights

### Color-Coded Filters
Color filters display actual colors as checkmarks:
```jsx
<span className="checkmark" style={{ backgroundColor: color }} />
```

### Product Cards
- 2px border with light gray color
- Hover effects for interactivity
- Flexbox layout for price and bag icon
- Responsive image sizing

### Navigation Bar
- Flexbox layout with space-around
- Icon sizing and spacing
- Search input with rounded corners
- Border-bottom separator

## Product Categories

### Sneakers (15 products)
Nike, Adidas, Puma athletic shoes and casual sneakers

### Flats (4 products)
Casual flat shoes and slip-ons

### Sandals (3 products)
Low-top casual footwear

### Heels (6 products)
High heels, stilettos, and formal shoes

## Brand Distribution

- **Nike**: 8 products
- **Puma**: 6 products
- **Adidas**: 7 products
- **Vans**: 5 products

## Price Ranges

- **$50**: Budget-friendly options
- **$100**: Mid-range products
- **$150**: Premium selections
- **$200**: High-end shoes

## Learning Outcomes

Through this project, you'll understand:

1. **State Management**: Managing multiple filter states
2. **Component Communication**: Props drilling and event handling
3. **Array Methods**: filter(), map(), indexOf()
4. **Controlled Components**: Input value and onChange patterns
5. **Conditional Rendering**: Dynamic UI based on state
6. **CSS Layout**: Flexbox and fixed positioning
7. **React Icons**: Icon library integration
8. **Code Organization**: Component-based architecture

## Best Practices Demonstrated

- **Component Reusability**: Button and Input components
- **Separation of Concerns**: UI, logic, and data separation
- **CSS Modularity**: Component-specific stylesheets
- **State Management**: Centralized state in App component
- **Event Handling**: Consistent handler patterns
- **Responsive Design**: Flexible layouts and wrapping

## Future Enhancements

Potential improvements for this project:

- Add shopping cart functionality
- Implement product detail pages
- Add user authentication
- Create wishlist feature
- Add sorting options (price, rating, popularity)
- Implement pagination or infinite scroll
- Add product comparison feature
- Create mobile-responsive sidebar (hamburger menu)
- Add loading states for better UX
- Implement local storage for cart persistence

## Known Limitations

- Uses Math.random() for keys (should use product IDs)
- No backend integration
- Static product data
- No cart management system
- No checkout process
- Limited to 28 products

## Deployment

Build and deploy the application:

```bash
# Build for production
npm run build

# Deploy to:
# - Vercel
# - Netlify
# - GitHub Pages
# - Firebase Hosting
```

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

**Muhammad Tehami** - Full Stack Developer

## Acknowledgments

- React.js team for the excellent documentation
- React Icons for the comprehensive icon library
- Amazon for product image hosting
- Open source community for inspiration

---

This project demonstrates practical e-commerce filtering patterns and serves as a foundation for building full-featured online stores with React.js.