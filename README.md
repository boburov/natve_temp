# ⚡ Expo Router + NativeWind Setup

Bu loyiha **Expo Router** va **NativeWind (TailwindCSS)** asosida qurilgan modern React Native app.

---

## 🚀 Boshlang‘ich o‘rnatish

```bash
npx create-expo-app myApp
cd myApp
npm install expo-router@latest babel-preset-expo@latest
npx expo install nativewind tailwindcss react-native-reanimated react-native-safe-area-context
⚙️ babel.config.js
js
Copy code
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: [require.resolve('expo-router/babel')],
  };
};
🔧 metro.config.js
js
Copy code
const { getDefaultConfig } = require('expo/metro-config');
const { withNativeWind } = require('nativewind/metro');

const config = getDefaultConfig(__dirname);

module.exports = withNativeWind(config, { input: './global.css' });
🎨 tailwind.config.js
js
Copy code
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ['./app/**/*.{js,jsx,ts,tsx}', './components/**/*.{js,jsx,ts,tsx}'],
  presets: [require('nativewind/preset')],
  theme: { extend: {} },
  plugins: [],
};
🧩 global.css
css
Copy code
@tailwind base;
@tailwind components;
@tailwind utilities;
💻 Namuna sahifa (app/index.js)
jsx
Copy code
import { Text, View } from 'react-native';

export default function Page() {
  return (
    <View className="flex-1 items-center justify-center bg-black">
      <Text className="text-white text-2xl font-bold">Hello, NativeWind 🌪️</Text>
    </View>
  );
}
▶️ Loyihani ishga tushirish
bash
Copy code
npx expo start -c
🪄 Natija
Agar hammasi to‘g‘ri bo‘lsa, qora fonli sahifada oq “Hello, NativeWind 🌪️” yozuvi chiqadi.
Bu degani — setup muvaffaqiyatli yakunlandi ✅

Made with ❤️ by boburov shukurullo
Copy code