***
# Pasos para instalar Automágica en Windows 7 o 10
***

## 1. instalar python 2.7

      Verificar PATH del sistema que estén:
      \Python27 
      \Python27\Scripts

      Si no estan, incluirlas en Variables del sistema

## 2. instalar pandoc-1.17.2-windows.msi 
      ( instalar para todos los usuarios )

## 3. instalar pdfrw-0.3.tar.gz
      pip install pdfrw

## 4. instalar gooey-0.9.2.3.zip
      pip install gooey

## 5. instalar wxPython3.0-win32-3.0.2.0-py27.exe

## 6. instalar Jinja2-2.9.6.tar
      pip install jinja2

      (MarkupsSafe se va a instalar también junto con esta librería)
      En caso que no lo haga
      Instalar MarkupSafe-0.23.tar
      pip instalar MarkupSafe

## 7. Instalar nose-1.3.7.tar
      pip install nose

## 8. instalar coverage-4.4.1.win32-py2.7.exe
***
## Con estos pasos, ya puede usar automágica con interfaz gráfica.

Desde C:\ .. \automagica-gui\python automagica.py

![Automagica](C:\Users\Usuario\Downloads\automagica.png)
***
## Hasta este paso se pueden generar libros EPUB únicamente
## Para generar libros PDF se necesita instalar la librería pdflatex
***
## Desde:
[http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe (para tener pdflatex.exe)](http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe)
