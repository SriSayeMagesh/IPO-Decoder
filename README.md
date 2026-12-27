# IPO Decoder
Upload an RHP/DRHP PDF and get an analysis with PDF page numbers. A static site with no server.

## Host on GitHub Pages
1. Create a repository on GitHub.
2. Unzip, then upload `index.html` and `README.md` to the top level of the repository.
3. Settings > Pages > Source: "Deploy from a branch" > branch `main`, folder `/ (root)` > Save.
4. Open the address GitHub shows (it can take a few minutes).

## API key
Each user enters their own Claude API key from the Claude Console. Usage is billed to that key.
**Never put your key in the code or the repository.**
To offer the site without users needing a key, you need a backend server that holds the key.

## Limits
- Long filings: only selected pages are analysed.
- Scanned pages and text inside images are not read.
- Results can contain errors. Not investment advice.
