## Install
* Clone [TAUV-Vision](https://github.com/Tartan-AUV/TAUV-Vision) wherever you please (`~/Documents/TAUV-Vision` is a good option).

    `git clone git@github.com:Tartan-AUV/TAUV-Vision.git`

    `git checkout yolact`
* Install Label Studio 

    `pip3 install label-studio`

## Directory Setup
* Create a working directory named `TAUV-Datasets` wherever you please (`~/Documents/TAUV-Datasets` is a good option).
* Create a directory `TAUV-Datasets/images`
* Create a directory `TAUV-Datasets/labels`
* Download your dataset split from the `splits` directory on Google Drive. Let `<NAME>` be the name of the split zip file (For a file named `2023-11-05_0.zip`, `NAME=2023-11-05_0`).
* Unzip `NAME.zip`. The resulting directory will have a name `<NAME>`.
* Move the directory `<NAME>` to `TAUV-Datasets/images/<NAME>`.
* Create a directory `TAUV-Datasets/labels/<NAME>`.
* Navigate to `TAUV-Vision`.
* Run Label Studio: `./label_studio/label_studio.sh <path to TAUV-Datasets>`

## Label Studio Setup
Follow the [video guide](https://www.youtube.com/watch?v=qxyz4dq6aMc). Use the following interface definition.
```
<View>
  <Image name="image" value="$image" zoom="true"/>
  
  <Header value="Bounding Boxes"/>
  <RectangleLabels name="bounding_box" toName="image">
    <Label value="torpedo_22_bootlegger_circle" background="rgb(255,0,0)"/>
    <Label value="torpedo_22_bootlegger_trapezoid" background="rgb(0,0,255)"/>
  </RectangleLabels>
  
  <Header value="Masks"/>
  <BrushLabels name="mask" toName="image">
    <Label value="torpedo_22_bootlegger_circle" background="rgba(255, 0, 0, 0.7)"/>
    <Label value="torpedo_22_bootlegger_trapezoid" background="rgba(0, 0, 255, 0.7)"/>
  </BrushLabels>
  
</View>
```

## Saving Results
* Follow video guide to sync the labels back to the target storage and export the JSON-MIN file.
* Rename the JSON-MIN file to `<NAME>.json`
* Upload the JSON-MIN file to the `raw_labels` directory on Google Drive.
* Create a zip file containing the Label Studio files: `zip -r <NAME>.zip TAUV-Datasets/labels/<NAME>`
* Upload the zip file to the `label_studio` directory on Google Drive.