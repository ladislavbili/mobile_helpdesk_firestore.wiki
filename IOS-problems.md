The issue can be fix by doing:
`npm add @babel/runtime`
`npm install`

`rm -rf node_modules/ && yarn cache clean && yarn install`
`node_modules/react-native/scripts/ios-install-third-party.sh`
`cd node_modules/react-native/third-party/glog-0.3.4`
`./configure`