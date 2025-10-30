# AI Tool Finder

A responsive web application that helps users find the right AI tool based on their specific requirements.

## Features

- **Search Functionality**: Find AI tools by typing your requirements
- **Category Filtering**: Browse tools by categories like image generation, text content, coding, etc.
- **Detailed Information**: View descriptions, key features, and links for each AI tool
- **Responsive Design**: Works on desktop and mobile devices

## How to Use

1. Open `index.html` in any modern web browser
2. Enter your requirement in the search box or select a category
3. Browse the suggested AI tools that match your needs
4. Click on "Visit Tool" to go to the official website of any tool

## Technologies Used

- HTML5
- CSS3 (with Flexbox for responsive layout)
- Vanilla JavaScript
- Font Awesome for icons

## Project Structure

- `index.html` - Main HTML structure
- `styles.css` - All styling and responsive design
- `script.js` - JavaScript functionality and AI tools database

## Customization

You can easily add more AI tools to the database by editing the `aiTools` array in `script.js`. Each tool should follow this format:

```javascript
{
    id: [unique_number],
    name: "Tool Name",
    category: "category_name",
    description: "Description of the tool",
    features: ["Feature 1", "Feature 2", "Feature 3"],
    link: "https://link-to-tool.com",
    keywords: ["keyword1", "keyword2", "keyword3"]
}
```

## License

This project is open source and available under the MIT License.

## Future Improvements

- Add more AI tools to the database
- Implement advanced filtering options
- Add user ratings and reviews
- Create a backend to store and update tools dynamically 