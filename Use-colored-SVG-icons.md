In order to use colored icons we can use an SVG sprite with all our icons & load it externally with `<use>` tag:

- Create an svg sprite file with a symbol for each icon

   ```
   <svg xmlns="http://www.w3.org/2000/svg">
     <symbol id="icon-1" viewBox="0 0 100 100">
       <title>Icon 1</title> 
       <path d="..."/>
     </symbol>
     <symbol id="icon-2" viewBox="0 0 100 100">
       <title>Icon 2</title> 
       <path d="..."/>
      </symbol>
   </svg>
   ```

- Add an svg icon in our html with an external reference to sprite file

   ```
   <svg id="icon-1">
     <use xlink:href="sprite.svg#icon-1"></use>
   </svg>
   ```

- Set icon style fill

   ```
   <style>
     #icon-1{
        fill: red;
     }
   </style>
   ```

- Add IE support with [svg4everybody](https://github.com/jonathantneal/svg4everybody) script

   ```
   <script src="/path/to/svg4everybody.js"></script>
   <script>svg4everybody(); // run it now or whenever you are ready</script>
   ```