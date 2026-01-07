# deploying-Node.js-app-on-AWS-EC2

1.security groups
SSH	22	My IP
Custom TCP	3000	Anywhere (0.0.0.0/0)

2.sudo apt update -y
sudo apt upgrade -y

3.To install node.js and npm
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs -y

4.to check version
node -v
npm -v

5.create a app dir
mkdir node-app
cd node-app

6.Initilize node project
npm init -y

7.Vi index.js
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Hello from Node.js on AWS EC2 🚀');
});

server.listen(3000, () => {
  console.log('Server running on port 3000');
});


8.Access Application
http://public ip:3000
