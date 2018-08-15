# How to use React Native Vector icons

### Install React Native Vector icons.
https://github.com/oblador/react-native-vector-icons

### Terminal
$npm install react-native-vector-icons --save

after installing any new dependency you need to link that with your project
Todo that run this in our case it's react-native-vector-icons
$ react-native link react-native-vector-icons //it will help to link dependency automatically

**Note:** Project recompilation and npm start is necessary in order to work everything properly.

Once done, see api to use vector icons.
In our case we are using material icons
https://material.io/tools/icons/?style=baseline

### Import icons in your project
import Icon from 'react-native-vector-icons/MaterialIcons'; 
const myIcon = (<Icon name="home" size={30} color="#FFF" />)

