# 🖥️ Code Editor

A modern, lightweight web-based code editor built with HTML, CSS, and JavaScript. This editor provides a clean interface for writing and editing code with separate panels for HTML, CSS, and JavaScript.

## ✨ Features

- **Multi-Panel Interface**: Dedicated panels for HTML, CSS, and JavaScript editing
- **Live Preview**: Real-time output rendering
- **Modern Dark Theme**: Sleek dark interface for comfortable coding
- **Responsive Design**: Works seamlessly across different screen sizes
- **Syntax Highlighting**: Clean code presentation with language-specific styling
- **Local Development**: Runs entirely in the browser without external dependencies

## 🚀 Demo

live link:-https://snazzy-kringle-cef4b6.netlify.app/

*A clean, professional interface with HTML, CSS, and JS panels*

## 🛠️ Technologies Used

- **HTML5**: Semantic structure and layout
- **CSS3**: Modern styling with flexbox/grid layouts
- **JavaScript**: Dynamic functionality and interactivity


## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/code-editor.git
   cd code-editor
   ```

2. **Open in browser**
   ```bash
   # Simply open index.html in your preferred browser
   open index.html
   # Or use a local server
   python -m http.server 3000
   # Then visit http://localhost:3000
   ```

3. **Start coding!**
   - Open the editor in your browser
   - Write HTML in the left panel
   - Add CSS styles in the middle panel
   - Include JavaScript in the right panel
   - See your results in the output panel

## 🎯 Usage

### Basic Usage
1. **HTML Panel**: Write your HTML markup
2. **CSS Panel**: Add styling and layout
3. **JavaScript Panel**: Include interactive functionality
4. **Output**: View your live results in real-time

### Example Code
```html
<!-- HTML Panel -->
<div class="container">
  <h1 id="title">Hello World</h1>
  <button onclick="changeColor()">Change Color</button>
</div>
```

```css
/* CSS Panel */
.container {
  text-align: center;
  padding: 20px;
}

#title {
  color: #3498db;
  font-family: Arial, sans-serif;
}

button {
  background: #e74c3c;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
}
```



## 🏗️ Project Structure

```
code-editor/
├── index.html          # Main HTML file
├── style.css           # CSS styles
├── script.js           # JavaScript functionality
├── README.md           # Project documentation
└── assets/             # Images and other assets
    └── screenshot.png  # Demo screenshot
```

## 🔧 Customization

### Themes
The editor supports easy theme customization. Modify the CSS variables in `style.css`:

```css
:root {
  --bg-primary: #1e1e1e;
  --bg-secondary: #2d2d2d;
  --text-primary: #ffffff;
  --accent-color: #007acc;
  --border-color: #3e3e3e;
}
```

### Adding Features
- **File Import/Export**: Add functionality to save and load projects
- **Syntax Highlighting**: Integrate libraries like Prism.js or CodeMirror
- **Auto-completion**: Add intelligent code suggestions
- **Multiple File Support**: Extend to handle multiple files per project

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/new-feature
   ```
3. **Commit your changes**
   ```bash
   git commit -m "Add new feature"
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/new-feature
   ```
5. **Open a Pull Request**

### Development Guidelines
- Follow consistent code formatting
- Add comments for complex functionality
- Test across different browsers
- Update documentation for new features

## 🐛 Bug Reports

If you find a bug, please create an issue with:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Browser and OS information

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by popular online code editors like CodePen and JSFiddle
- Built with modern web technologies and best practices
- Thanks to the open-source community for inspiration and resources

## 📞 Contact

- **GitHub**: [@yourusername](https://github.com/KAMADO-999)
- **LinkedIn**: [Aditya Srivastava](https://www.linkedin.com/in/aditya-srivastava-4ba9b5324)

---

⭐ **Star this repository if you found it helpful!**

*Made with ❤️ by Aditya Srivastava*
