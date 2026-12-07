# AI web generator

## Version 1

Contains 5 files:
- `artykul.html` - generated article HTML
- `Artykul.txt` - input article text
- `podglad.html` - preview page with the generated content
- `Program.py` - generator script
- `szablon.html` - page template

`szablon.html` contains no JavaScript and no article content.
`podglad.html` contains the content from `artykul.html`.

To check how everything works in this case, simply open `podglad.html` in your browser.

## Version 2

Contains 4 files:
- `artykul.html` - generated article HTML
- `Artykul.txt` - input article text
- `Program.py` - generator script
- `szablon.html` - page template

`szablon.html` contains JavaScript that loads the generated article.

For everything to work correctly:
1. Navigate to the folder containing the files
2. Open a console and enter:
   ```bash
   python -m http.server
   ```
   This will start a Python server.
   By default, the server will run at: http://localhost:8000.
3. Open your browser and go to: http://localhost:8000/szablon.html.

After performing these actions, the page should load correctly with the article content.

## Safety First

For security reasons, the API key is read from a `.env` file, which is git-ignored. The structure of the .env file is as follows:
```bash
OPENAI_API_KEY="sk-..."
```
Replace the value with your own key.