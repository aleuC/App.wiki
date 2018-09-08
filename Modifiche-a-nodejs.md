### Per utilizzare il livereload in android con dei moduli di ionic-native è necessario modificare il file

**node_modules/@ionic/app-scripts/dist/dev-server/serve-config.js**

cambiando 

`path.join('platforms', 'android', 'app', 'src', 'main', 'assets', 'www')`

in

`path.join('platforms', 'android', 'app/src/main', 'assets', 'www')`