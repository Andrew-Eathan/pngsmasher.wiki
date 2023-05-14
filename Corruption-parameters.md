These parameters are the backbone of pngfucker and give it its signature look and effect.  

# `-shift (default 0)`  
Bitshift the image buffer to the right by this amount.  
Negative amounts shift to the left!  
| Original | `-shift 1` | `-shift -8` | `-shift -3` |
| :------: | :--------: | :---------: | :---------: |
| ![original](https://cdn.discordapp.com/attachments/901154533730828328/1012441498308059216/cioss.png) | ![output](https://user-images.githubusercontent.com/42521608/186751347-7c7aef9c-1332-4f4b-b451-ecd2b1a0ee10.png) | ![output](https://user-images.githubusercontent.com/42521608/186753677-a504ce8f-d0dc-4f6b-97a8-b1f99b404a57.png) | ![output](https://user-images.githubusercontent.com/42521608/186754789-8f424bd1-a3c1-4830-bbe6-7d6e8e7c46f5.png) |
| | Shifting one bit<br>leaves the image<br>mangled-looking. | Because the image<br>was shifted 8 bits,<br>the color channels<br>have moved, turning<br>the green to blue.|


#2: `pngsmasher.cli -input cioss.png -seed 0 -shift 1 -splits 0 -regions 0 -crunch 100`  
#3: `pngsmasher.cli -input cioss.png -seed 0 -shift -8 -splits 0 -regions 0 -crunch 100`  
#4: `pngsmasher.cli -input cioss.png -seed 0 -shift -3 -splits 0 -regions 0 -crunch 100`
  
***

# `-regions (default 4)`  
Creates corrupted "regions". This bitshifts the image buffer in a small area and swaps image bytes around.  
This property has two sub-properties:
#### `-rmin (def. -8)`  
Minimum region size in height pixels.  
#### `-rmax (def. -5)`  
Maximum region size in height pixels.  
  
Positive values for rmin and rmax are how many Y lines the corruption should span for.  
If you pass negative values, the property will be set to `height / abs(rmin or rmax)`, where abs = the positive value of a number.  
For example, a 1000x500 image with `-rmin -5` and `-rmax -2` means `rmin = 500 / 5 = 100`, and `rmax = 500 / 2 = 250`.

| Original | `-regions 3`<br>`-rmin 5` `-rmax 10`<br>+ `+bg`<br>for visibility | `-regions 32`<br>`-rmin 2` `-rmax 12`<br>+ `+bg`<br>for visibility | `-regions 4`<br>`-rmin 10` `-rmax 15`<br>+ `+bg`<br>+ `-crunch 60` |
| :------: | :--------: | :-----------------: | :---------: |
| ![eathan](https://user-images.githubusercontent.com/42521608/186766074-cc400495-9510-41d4-afc3-8837fa836e30.png) | ![output](https://user-images.githubusercontent.com/42521608/186766032-b1c6df47-9a54-4d4a-abfa-ae46301e80df.png) | ![output](https://user-images.githubusercontent.com/42521608/186766389-2de08625-b4c0-403c-8979-a8870ffd4834.png) | ![output](https://user-images.githubusercontent.com/42521608/186766876-da7d85e9-59f1-4c8b-b619-8400566eb0a9.png) |

#2: `pngsmasher.cli -input eathan.png -seed 1 -splits 0 -regions 3 -rmin 5 -rmax 10 -crunch 100 +bg`  
#3: `pngsmasher.cli -input eathan.png -seed 1 -splits 0 -regions 32 -rmin 2 -rmax 12 -crunch 100 +bg`  
#4: `pngsmasher.cli -input eathan.png -seed 1 -splits 0 -regions 4 -rmin 10 -rmax 15 -crunch 100 +bg -crunch 60`    

***

# `-splits (default 2)`  
A corruption effect where the image buffer is crunched and expanded, to give the effect of the image being sliced in half horizontally.  
This simulates missing chunks and bits of a real corrupted image.  
NOTE: This also performs a bitshift, but it doesn't reverse it afterwards on purpose, leaving the image glitched after a split.  
This means that everything in your image will be glitched below the split line. This might be good or bad depending on what you want!  
This property has two sub-properties:
#### `-splitmin (default 0)`  
Minimum split start area in height percentage. All splits will not appear higher than this on the image.  
#### `-splitmax (default 100)`  
Maximum split start area in height percentage. All splits will not appear lower than this on the image.

| Original | `-splits 2`<br>+ `-seed 2`<br>+ `-crunch 50`<br>+ `+bg` | `-splits 4`<br>+ `-seed 7`<br>+ `-crunch 60`<br>+ `+bg` | `-splits 2`<br>`-seed 2` `-splitmin 50`<br>+ `-crunch 60`<br>+ `+bg` |
| :------: | :--------: | :-----------------: | :---------: |
| ![eathan](https://user-images.githubusercontent.com/42521608/186766074-cc400495-9510-41d4-afc3-8837fa836e30.png) | ![output](https://user-images.githubusercontent.com/42521608/186893560-2e12267b-37fe-4eca-b4c9-0a2fe502af76.png) | ![output](https://user-images.githubusercontent.com/42521608/186893281-8200fa52-78f8-4b1f-b55c-73ee6aba1068.png) | ![output](https://user-images.githubusercontent.com/42521608/186893859-50f7f30a-9ce1-4c34-9bf4-838ab35d9157.png) |
| | | | `-splitmin 50` forces<br>image splits to<br>always appear<br>at below 50% of the<br>image height|

#2: `pngsmasher.cli -input eathan.png -seed 2 -splits 2 -regions 0 -crunch 50 +bg`  
#3: `pngsmasher.cli -input eathan.png -seed 7 -splits 4 -regions 0 -crunch 60 +bg`  
#4: `pngsmasher.cli -input eathan.png -seed 2 -splits 2 -regions 0 -crunch 50 +bg -splitmin 50`
 
** **  

`-splitmin` being used to only glitch the reflection side of an APNG:
| Original | Without `-splitmin` | `-splitmin 60` |
| :------: | :--------: | :---------: |
| ![apngtest](https://github.com/Andrew-Eathan/pngsmasher/assets/42521608/b4792f21-e128-4a1b-a73d-eca12ad11072) | ![output_0_106](https://github.com/Andrew-Eathan/pngsmasher/assets/42521608/9c220b2b-a1b3-4463-8e27-2bb2364988a5) | ![output_0_108](https://github.com/Andrew-Eathan/pngsmasher/assets/42521608/88c77ce7-ec43-4148-9450-f3b892f9ea1b) |

#2: `pngsmasher.cli -input apngtest.png -seed 2 -splits 2 -regions 0 -crunch 50`  
#3: `pngsmasher.cli -input apngtest.png -seed 2 -splits 2 -regions 0 -crunch 50 -splitmin 60`
 
Animated `-splits` corruption example:
| Original | Splits |
| :------: | :--------: |
| ![original](https://cdn.discordapp.com/attachments/901154533730828328/1012441498308059216/cioss.png) | ![output](https://user-images.githubusercontent.com/42521608/186894494-6f86d707-5946-4d16-848e-5982be48da8d.png) |  

`pngsmasher.cli -input cioss.png -frames 40 -fps 10 -breaks 55 -crunch 60 -seed 100 -splits 1 -regions 0 -shift 0 -div 1 +bg -rmin -10 -rmax -8`
