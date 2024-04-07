Welcome to the fca-unofficial wiki!
# Cài Đặt
```sh
npm install dinovn-fca
yarn add dinovn-fca
pnpm add dinovn-fca
```
# Ví dụ sử dụng
Cài đặt dinovn-fca
```sh
npm install dinovn-fca
yarn add dinovn-fca
pnpm add dinovn-fca
```
- Hãy thử bắt đầu nhé
## Login với mật khẩu
```js
const login = require("dinovn-fca");

login({ email: "Mail/Số điện thoại", password: "Mật khẩu" }, (err, api) => {
  if (err) return console.error(err);
  api.listenMqtt((err, message) => {
    if (err) return console.error(err);
    console.log(message);
  });
});
```
## Login bằng appstate
```js
const fs = require("fs");
const login = require("dinovn-fca");

login(
  { appState: JSON.parse(fs.readFileSync("./appstate.json", "utf8")) },
  (err, api) => {
    if (err) return console.error(err);

    api.listenMqtt((err, message) => {
      if (err) return console.error(err);
      console.log(message);
      
    });
  }
);
```
### Sao để lấy appstate
- Cách đễ nhất để lấy là dùng [cái này](/c3cbot/c3c-fbstate)
# Chưa hiểu api, message là gì ????
- Trong `api` có gì 🤔 xem tại [đây]()
- Vậy còn `message` là cái gì ????? [vô đây nhé](/Dino-VN/fca-unofficial/wiki/Mqtt-events)