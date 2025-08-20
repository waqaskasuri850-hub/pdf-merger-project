# KASURI TOOLS - PDF Merger & Document Processing Suite

A comprehensive web application providing professional-grade tools for PDF manipulation, document conversion, and QR code operations. Built with Next.js, TypeScript, and Tailwind CSS.

## 🚀 Features

### Available Tools

#### 1. **PDF Merger** ✅
- Merge multiple PDF documents into one file
- Drag & drop interface for easy file management
- Reorder pages before merging
- Preserve formatting and quality
- Support for up to 10 files, 50MB each

#### 2. **Word to PDF Converter** ✅
- Convert Word documents (.doc, .docx) to PDF
- Support for RTF, TXT, and ODT formats
- Format preservation and high-quality output
- Batch conversion capabilities
- Maximum file size: 50MB

#### 3. **Image to PDF Converter** ✅
- Convert multiple images to PDF documents
- Support for JPG, PNG, GIF, BMP, TIFF, WebP
- Customizable page settings (A4, Letter, Legal)
- Portrait/landscape orientation options
- Quality control settings

#### 4. **QR Code Generator** ✅
- Generate QR codes for various content types:
  - Website URLs
  - Plain text
  - Email addresses
  - Phone numbers
  - Location information
  - WiFi network credentials
- Customizable colors and sizes
- Error correction levels
- High-resolution output

#### 5. **QR Code Scanner** ✅
- Scan QR codes from uploaded images
- Real-time camera scanning
- Support for multiple content types
- Instant content recognition
- Copy content or visit URLs directly

#### 6. **PDF Splitter** ✅
- Split large PDFs into smaller files
- Multiple splitting methods:
  - Page ranges (5 pages each)
  - Individual pages
  - Custom page ranges
- Custom output naming
- Batch processing

## 🛠️ Technology Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS, Framer Motion
- **PDF Processing**: PDF-lib
- **QR Code**: qrcode, jsqr
- **Icons**: Lucide React
- **Forms**: React Hook Form, Zod validation

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd pdf-merger-project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🚀 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run type-check` - Run TypeScript type checking

## 📁 Project Structure

```
src/
├── app/
│   ├── about/           # About page
│   ├── tools/           # Tools directory
│   │   ├── pdf-merge/   # PDF Merger tool
│   │   ├── word-to-pdf/ # Word to PDF converter
│   │   ├── image-to-pdf/ # Image to PDF converter
│   │   ├── qr-generate/ # QR Code generator
│   │   ├── qr-scan/     # QR Code scanner
│   │   ├── pdf-split/   # PDF Splitter
│   │   └── page.tsx     # Tools index page
│   ├── globals.css      # Global styles
│   ├── layout.tsx       # Root layout
│   └── page.tsx         # Home page
├── components/           # Reusable components
│   ├── Header.tsx       # Navigation header
│   └── Footer.tsx       # Footer component
├── tailwind.config.js   # Tailwind configuration
└── package.json         # Dependencies and scripts
```

## 🎨 Design Features

- **Modern UI/UX**: Clean, professional interface with smooth animations
- **Responsive Design**: Mobile-first approach with responsive layouts
- **Accessibility**: Proper ARIA labels and keyboard navigation
- **Dark Mode Ready**: CSS variables for easy theme switching
- **Animations**: Smooth transitions and micro-interactions using Framer Motion

## 🔧 Configuration

### Tailwind CSS
The project uses a custom Tailwind configuration with:
- Extended color palette
- Custom font families
- Responsive breakpoints
- Custom animations and keyframes

### Environment Variables
Create a `.env.local` file for any environment-specific configurations:
```env
NEXT_PUBLIC_APP_NAME=KASURI TOOLS
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy automatically on push

### Other Platforms
- **Netlify**: Use `npm run build` and deploy the `out` directory
- **AWS S3**: Build and upload static files
- **Docker**: Use the provided Dockerfile

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [PDF-lib](https://pdf-lib.js.org/) for PDF manipulation
- [qrcode](https://github.com/soldair/node-qrcode) for QR code generation
- [jsqr](https://github.com/cozmo/jsQR) for QR code scanning
- [Framer Motion](https://www.framer.com/motion/) for animations
- [Tailwind CSS](https://tailwindcss.com/) for styling

## 📞 Support

For support and questions:
- Create an issue on GitHub
- Contact the development team
- Check the documentation

---

**KASURI TOOLS** - Smart Tools for Smarter People
