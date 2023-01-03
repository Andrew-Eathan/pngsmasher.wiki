These properties control effects applied before the actual corruption effects.  
These usually make the image prettier!  
percent `-crunch`, bool `-/+bg`, and int `-div` are especially useful.

# float `-contrast (-1 to 1, default 0)`
Image contrast applied before corruption. 0 is neutral (no change), -1 is the lowest contrast, 1 is the highest.
| Original | No contrast | `-contrast 0.5` | `-contrast -0.5` |
| :------: | :--------: | :---------: | :---: |
| ![eathan](https://user-images.githubusercontent.com/42521608/186766074-cc400495-9510-41d4-afc3-8837fa836e30.png) | ![output](https://user-images.githubusercontent.com/42521608/186897373-6254a0c0-f3fa-4843-be81-cbfd83806577.png) | ![output](https://user-images.githubusercontent.com/42521608/186897311-49ecb6f1-b2ed-4cb9-8a30-b063c63afb53.png) | ![output](https://user-images.githubusercontent.com/42521608/186897465-75258862-30f1-48a2-846b-b6770e5d40e2.png) |
  
#2: `pngsmasher.cli -input eathan.png -frames 20 -fps 10 -crunch 60 -seed 50 -splits 1 -div 1 +bg -rmin -10 -rmax -8`  
#3: `node pngfucker.js -input eathan.png -frames 20 -fps 10 -crunch 60 -seed 50 -splits 1 -div 1 +bg -rmin -10 -rmax -8 -contrast 0.5`  
#4: `node pngfucker.js -input eathan.png -frames 20 -fps 10 -crunch 60 -seed 50 -splits 1 -div 1 +bg -rmin -10 -rmax -8 -contrast -0.5`


# int `-mul (default 1)`
Multiplies output image size by this value.  
  
# int `-div (default 1)`
Divides output image size by this value.  
This is often useful, because corruption on large, detail-filled images often looks bad.  
`-div` and `-crunch` is a good combination to make corruption look better!

**Note that both -mul and -div are applied! You can use them like a fraction. `-mul 3 -div 4` resizes the image to ¾ of its original size!**
  
# percent `-crunch (default 100)`
Resizes image to this percentage in pre-processing, and resizes them back to normal in post-processing, to "crunch" the pixels.  
This gives a nice, pixel-like effect to the glitching, and it mostly works well with small low-detail images (256x256, 512x512, you get the idea)  
This parameter is a good alternative to -div, because you won't have to resize it back to normal size afterwards.  
Resizing and crunching uses nearest-neighbor interpolation, so you can enjoy crispy glitching.   

This parameter has an alternative out of two parameters:
## int `-crwidth (default 0, 0-width)`
## int `-crheight (default 0, 0-height`

Setting both `crwidth` and `-crheight` will ignore `-crunch`. The image will be crunched to those two values and back to normal, instead of a percentage!

| Original<br>non-corrupted | `-crunch 100`<br>(has no effect) | `-crunch 50` | `-crunch 15` |
| :------: | :--------: | :---------: | :---: |
| ![eathan](https://user-images.githubusercontent.com/42521608/186766074-cc400495-9510-41d4-afc3-8837fa836e30.png) | ![output](https://user-images.githubusercontent.com/42521608/186906314-9dfd4505-9d5a-4f6a-9d30-c500f6f47f4b.png) | ![output](https://user-images.githubusercontent.com/42521608/186906208-5340fdc0-3715-4512-b57d-71354dbafcee.png) | ![output](https://user-images.githubusercontent.com/42521608/186906680-867a5cfe-aec3-4b1e-b00f-a00ae91c72d5.png) |

#2: `pngsmasher.cli -input eathan.png -seed 2 -splits 1 -splitmin 50 +bg -regions 3 -crunch 100`  
#3: `pngsmasher.cli -input eathan.png -seed 2 -splits 1 -splitmin 50 +bg -regions 3 -crunch 50`  
#4: `pngsmasher.cli -input eathan.png -seed 2 -splits 1 -splitmin 50 +bg -regions 3 -rmin 2 -rmax 5 -crunch 15`

# bool `-/+bg`
Normally, due to the way pngfucker corrupts images, alpha bits get mangled with RGB bits, causing changes in transparency for some pixels.  
Usually, it looks way too "bright" on a white background, so `+bg` underlays a background behind the image, increasing the contrast of the image in the process and giving the corruption a nice rough effect.  
You can control `+bg`'s background color with three extra parameters, which all default to 0 (black):

## int `-bgred (default 0, 0-255)`
## int `-bggreen (default 0, 0-255)`
## int `-bgblue (default 0, 0-255)`

There's also a fourth parameter that makes it so the background doesn't appear under nearly transparent pixels:
## bool `-/+bgclamp (default true)`
This helps avoid flashing imagery in transparent APNGs, and overall helps!
By default, this is on, and it should only be disabled for very specific purposes.


| Original | Without `+bg` | `+bg` |
| :------: | :--------: | :---------: |
| ![eathan](https://user-images.githubusercontent.com/42521608/186766074-cc400495-9510-41d4-afc3-8837fa836e30.png) | ![output](https://user-images.githubusercontent.com/42521608/186908284-dcfa3533-826a-4d66-a325-1f61f0513410.png) | ![output](https://user-images.githubusercontent.com/42521608/186908208-a0197745-575e-4e85-8d2f-464dcc6f8f90.png) |

**NOTE**: If you're viewing this with a dark theme (or anything that makes the page dark), you might not see the difference easily   

#2: `pngsmasher.cli -input eathan.png -seed 2 -splits 1 -splitmin 50 -crunch 50`  
#3: `pngsmasher.cli -input eathan.png -seed 2 -splits 1 -splitmin 50 -crunch 50 +bg`

# bool `-/+ntsc (default false)`
This enables my own attempt at making an NTSC filter! This blurs the image horizontally and gives it a fringe (alternating pixel row shifts to the left and right)
I can't add examples right now, but check the README for NTSC examples at the bottom!
This has 3 sub-parameters:

## int `-fringe (default 1, 0-image width)`
Controls how far the fringe drifts. If you modify the code, you can change the direction, but by default this goes to the right only.

## int `-xblur (default 2, 0-image pixel count)`
This sets how many samples are used for the NTSC blurring effect (horizontal pixels). The power lowers exponentially with each new sample. The higher this number, the wider the blur streaks go.

## int `-xblurpower (default 1, 0 < power < infinity)`
This controls the blur power. (how strong the blur color is)
For weaker blur coloring, set this to around 0.5, and for smudgier blurs, set to 2-3.
Setting this to zero will turn the image black (division by zero) so don't do that lol

# bool `-/+grayabb (default false)`
Enables a fancy "grayscale chroma abberation" effect that i created by accident while working on the NTSC filter. This also has the effect of blurring horizontally, just like the NTSC filter!
You can control it with three sub-parameters:

## int `-grayabbsize (default 2, 0-pixel count)`
Identical to `-xblur` in functionality
## int `-grayabbpower (default 1, 0 < power < infinity)`
Identical to `-xblurpower` in functionality
## int `-grayabbdetune (default 2, 0-pixel count`
This controls how far apart the red and blue chroma abberation channels go "out of tune" on the image. Usually, a value of 1 works well enough.
  
***
***
***
***
***
  
`-clamp` is broken for now, not sure what causes it to break
i haven't tested enough, but i think it only breaks when `-mul`, `-div` and/or `-crunch` are used
# ~~`-clamp (def. 1, 0 - no, 1 - yes)`~~
~~This "localises" the corruption on a transparent image/APNG, ignoring corruption outside the "main area" of the image (unless its pixel delta is >64)  
Without it, corruption affects the whole image. See the examples below for more information!~~

<details>
<summary><b>Epilepsy warning, flashy example</b></summary>

| Original | Without `+clamp` | `+clamp` |
| :------: | :--------: | :---------: |
| ![cube](https://cdn.discordapp.com/attachments/419150279137820673/1012691998962094250/cube.png) | ![output](https://cdn.discordapp.com/attachments/419150279137820673/1012693615673352252/output.png) | ![output](https://cdn.discordapp.com/attachments/419150279137820673/1012693555271176263/output.png) |

#2: `pngsmasher.cli -input cube.png -seed 0`  
#3: `pngsmasher.cli -input cube.png -seed 0 +clamp`
</details>

