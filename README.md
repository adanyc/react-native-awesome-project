# Preparación de mi entorno

- Tienes que tener Ruby 3.2.2
- Instala `rbenv` para poder gestionar Ruby sin tocar los archivos internos de Apple. `brew install rbenv`
- En esa misma terminal, sin cerrarla, ejecuta `rbenv init` para `rbenv` que se agregue al `.zprofile`
- Instala Ruby 3.2.2 con `rbenv install 3.2.2`
- Establece esa versión como global con `rbenv global 3.2.2`
- Cierra todas las sesiones del terminal
- Abre una nueva sesión del termina y comprueba con `ruby -v`
- Actualiza las gemas con `gem update --system 4.0.15`
- Instala el `bundler` con `gem install bundler`
- Cierra todas las sesiones del terminal

# Instalación

- Limpiar todo con `npm run nuke`
- Ejecutar `npm install` para instalar los `node_modules`

## ios

- Ejecutar `bundle install` para preparar y asegurar la versión correcta de CocoaPods en tu Mac. Si te sale error, quizá debas desinstalar alguna versión vieja de `bundler`, hazlo con `gem install bundler` y refresca con `rbenv rehash`. Si aun te sigue saliendo error, elimina tu `Gemfile.lock` quizá allí sigue apuntando al bundle viejo.
- Ingresar a la carpeta `ios/` y ejecutar `bundle exec pod install`. Esto usará el CocoaPods del paso anterior para buscar dentro de `node_modules/` y enlazar todo el código a tu app de Apple.

# Ejecución

## ios

- Debes tener instalado xcode
- Debes tener un emulador de ios
- Levantar el proyecto con `npm run ios`