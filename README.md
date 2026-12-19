# Shop Ledger
 
Offline-first order management app for aluminium fabrication shops. Track doors, windows, grills and custom jobs with measurements, automatic pricing, photos and printable invoices. Runs from a single HTML file with no server.
 
## Features
 
- Orders with customer details, size, quantity, finish and status tracking
- Automatic pricing: width × height × quantity × rate per sq.ft
- Custom item types with default rates
- Camera and gallery photo capture, with a photo gallery
- Dashboard, customer list and printable invoices
- Backup and restore to JSON
 
## Tech Stack
 
- HTML5, CSS3, vanilla JavaScript (no frameworks)
- IndexedDB for local storage
- Canvas API for photo compression
- File and Blob APIs for upload and backup
 
## Usage
 
Open `index.html` in any modern browser.
 
To host it free, enable **Settings → Pages** on GitHub and deploy from the `main` branch.
 
## Note
 
Data is stored in the browser on the device in use and is not synced. Use **Settings → Download Backup** regularly.
 
## License
 
MIT
