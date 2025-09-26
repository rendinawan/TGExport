# 📱 TGExport - Telegram Export to CSV Converter

A simple web application to convert Telegram export JSON files to CSV format for easy data analysis in spreadsheet applications.

## ✨ Features

- **Drag & Drop Interface** - Simple file upload with drag and drop support
- **Real-time Processing** - Instant parsing and conversion of Telegram exports
- **Live Preview** - See converted data before downloading
- **UTF-8 Support** - Proper handling of emojis and special characters
- **Statistics Dashboard** - View message counts and export details
- **Clean CSV Output** - Properly formatted CSV with escaped special characters

## 🚀 Quick Start

1. **Download or clone** this repository
2. **Open `index.html`** in any modern web browser
3. **Upload your Telegram export** (usually `result.json`)
4. **Review the preview** and statistics
5. **Click Download** to get your CSV file

## 📊 Exported Data

The CSV file includes the following columns:

| Column   | Description                           |
| -------- | ------------------------------------- |
| ID       | Message ID                            |
| Type     | Message type (message, service)       |
| Date     | Formatted timestamp                   |
| From     | Sender name or actor                  |
| Text     | Message content                       |
| Reply To | Replied message ID                    |
| Action   | Service action (for service messages) |
| Members  | Member list (for group actions)       |

## 🔧 Technical Details

- **Frontend**: Vanilla HTML, CSS, and JavaScript
- **File Processing**: Client-side JSON parsing
- **Export Format**: RFC 4180 compliant CSV
- **Encoding**: UTF-8 with BOM for Excel compatibility
- **Browser Support**: All modern browsers

## 📁 File Structure

```
TGExport/
├── index.html          # Main web application
└── README.md           # This file
```

## 🎯 How to Get Telegram Export

1. Open **Telegram Desktop**
2. Go to **Settings** → **Advanced** → **Export Telegram Data**
3. Select **Messages** and choose your chat
4. Choose **JSON** format
5. Wait for export to complete
6. Use the generated `result.json` file with this converter

## 💡 Tips

- **Large files** may take a moment to process
- **Emojis and special characters** are preserved in the CSV
- **Service messages** (like group creation) are included
- **Multi-line messages** are converted to single lines for CSV compatibility

## 🐛 Troubleshooting

**Emojis appear as garbled characters in Excel?**

- The CSV includes UTF-8 BOM for proper encoding
- Alternatively, import CSV via Data → From Text/CSV in Excel

**Large file processing slow?**

- Processing happens in the browser, larger files take more time
- All processing is done locally - no data is uploaded anywhere

## 📝 License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

## 🤝 Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

---

**Made with ❤️ for easier Telegram data analysis**
**Created by [Rendi Gunawan](https://github.com/rendinawan) - 2025**
