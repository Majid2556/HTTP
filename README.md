# HTTP
const http = require('http');

const server = http.createServer((req, res) => {
  if (req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end('<h1>Hello world! 🚀</h1><p>server Node.js active</p>');
  } else if (req.url === '/api') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ message: 'from API', status: 'success' }));
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('404 - page Not found');
  }
});

server.listen(3000, () => {
  console.log('good and active ');
});
