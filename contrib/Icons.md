Let `XXX` be the name of your new icon.

## Get the SVG file

From the Zeplin dashboard:
1. Select the screen with your icon.
2. Select the icon.
3. Find the image in the `Assets` section on the right panel.
4. Save it to `src/svg/source/icons/IconXXX.svg`.

## Compile the `SVGIconXXX.re` file

1. Run the svg compilation: `yarn svg`.
2. Add license header to your new `SVGIconXXX.re` file.
3. Commit only changes that concern your icon and discard the rest.

## Create the `XXX` module

Edit `src/components/Icons.re` and add you icon.

```
+ module XXX = Make(SVGIconXXX);
```

## That's it!

Use it where you want. e.g.:

```
    <ButtonAction onPress text="XXX" icon=Icons.XXX.build />;
```

## Troubleshooting

* Make sure you get the right icon. For instance, some places/options
  on Zeplin add background, or make some optimization about SVG.
* Some SVGs fail to pass the `yarn svg` step. Try to simplify the SVG
  in order to have only one path (e.g. using Inkscape).
