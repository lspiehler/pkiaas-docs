---
title: Use Your Own API as an Inventory Source
description: Run a small sample API that answers PKIaaS.io from a device list of your own, and connect it as a custom inventory source.
---
Use an API of your own when your devices are in a spreadsheet, a database or an MDM that a mapping can't ask directly. This page has a complete sample. It needs a current version of [Node.js](https://nodejs.org) and no other packages.

**How it was tested** - With this sample API on a public `https://` address, the pkiaas command line and the PKIaaS.io website. No device was enrolled through it.

## 1. Make the device list
Save your devices as `devices.json` in a new folder.
```
[
  {
    "id": 1207,
    "serial": "EXAMPLE0003",
    "name": "Warehouse iPad 3",
    "managed": true,
    "user": { "name": "Alex Example", "email": "alex@example.com" }
  },
  {
    "id": 1208,
    "serial": "EXAMPLE0004",
    "name": "Returned iPad",
    "managed": false,
    "user": null
  }
]
```

## 2. Make the key
PKIaaS.io sends this key with every request. In the same folder, run
```
(umask 077; openssl rand -hex 32 > api-key.txt)
```

## 3. Run the API
Save this as `device-api.mjs` in the same folder.
```
// A small device list API: GET /devices/<serial number> answers one device of devices.json as JSON.
// Start it with: node device-api.mjs
import { createHash, timingSafeEqual } from 'node:crypto';
import { readFileSync } from 'node:fs';
import { createServer } from 'node:http';

const key = readFileSync('api-key.txt', 'utf8').trim();
if (key.length < 32) {
  throw new Error('api-key.txt must have a random key of at least 32 characters');
}

const digest = (text) => createHash('sha256').update(text).digest();
const rightKey = (given) => typeof given === 'string' && timingSafeEqual(digest(given), digest(key));

const server = createServer((request, response) => {
  const answer = (status, body) => {
    response.writeHead(status, { 'Content-Type': 'application/json' });
    response.end(JSON.stringify(body));
    console.log(new Date().toISOString(), request.headers['x-request-id'] ?? '-', status);
  };
  // the key first, so that nobody without it learns which devices exist
  if (!rightKey(request.headers['x-api-key'])) {
    return answer(401, { error: 'wrong or missing X-Api-Key' });
  }
  const [, serial] = /^\/devices\/([A-Za-z0-9._-]{1,64})$/.exec(request.url) ?? [];
  if (request.method !== 'GET' || serial === undefined) {
    return answer(400, { error: 'use GET /devices/<serial number>' });
  }
  let device;
  try {
    // read for each request, so a change to the list counts at once
    device = JSON.parse(readFileSync('devices.json', 'utf8')).find((one) => one.serial === serial);
  } catch (err) {
    console.error(`devices.json isn't a list of devices: ${err.message}`);
    return answer(500, { error: 'the device list cannot be read' });
  }
  return device ? answer(200, device) : answer(404, { error: 'unknown device' });
});

// only this computer can reach it: a web server with a certificate goes in front of it
server.listen(18200, '127.0.0.1', () => console.log('Listening on http://127.0.0.1:18200'));
```
Start it with `node device-api.mjs`. It answers only on the computer it runs on, at port 18200. The device list is read again for every request, so you can change it at any time.

## 4. Publish it with HTTPS
PKIaaS.io needs a public host name with a certificate. This is a complete [Caddy](https://caddyserver.com) configuration, and Caddy gets the certificate by itself. Any web server works.
```
inventory.example.com {
	reverse_proxy 127.0.0.1:18200
}
```

## 5. Add it to PKIaaS.io
Save this mapping as `mapping.json` and replace `inventory.example.com` with your host name.
```
{
  "login": {
    "type": "api-key",
    "header": "X-Api-Key"
  },
  "request": {
    "method": "GET",
    "url": "https://inventory.example.com/devices/{serial}"
  },
  "fields": {
    "serial": "serial",
    "deviceName": "name",
    "mdmDeviceId": "id",
    "userEmail": "user.email",
    "userName": "user.name"
  },
  "managed": [
    {
      "field": "managed",
      "in": [true]
    }
  ],
  "notFoundStatus": 404
}
```
Then test it with a device from your list, and add it.
```
pkiaas acme inventory source test --file mapping.json --credential-file key=api-key.txt --serial EXAMPLE0003
pkiaas acme inventory source create --name "Device list" --type custom --file mapping.json --credential-file key=api-key.txt
```
The first device should be found. `EXAMPLE0004` should be found, but not accepted, because its `managed` value is false. A serial number that isn't in the list should be not found.

## The mapping line by line
* **login** - The key goes in the header `X-Api-Key`.
* **request** - The serial number is the last part of the URL.
* **fields** - The names on the left are those of PKIaaS.io, and the names on the right are those in `devices.json`. `user.email` is the `email` inside `user`.
* **managed** - Only devices whose `managed` value is `true` are accepted. To stop a device from getting a new certificate, set it to `false` or remove the device from the list.
* **notFoundStatus** - The API answers 404 for a device that isn't in the list.

There is no `device`, because the whole answer is the device.
