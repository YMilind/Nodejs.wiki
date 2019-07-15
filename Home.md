Welcome to the Nodejs wiki!

installation steps for centos

yum install -y gcc-c++ make

curl -sL https://rpm.nodesource.com/setup_10.x | sudo -E bash -

 yum install nodejs

# yarn installation 

npm install yarn -g

#create demo server 
vim demo_server.js

Using Boilerplate pattern to create app

npx create-react-app my-app

yarn start
 
/*

var http = require('http');
http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Welcome Node.js');
}).listen(3001, "127.0.0.1");
console.log('Server running at http://127.0.0.1:3001/');

*/

node --debug demo_server.js


