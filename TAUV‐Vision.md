# Datasets
## `SegmentationDataset`

* `look-dead-game-story/`

    * `meta.json`
    * `splits.json`
    * `classes.json`
    * `data/`
        * `0000.png`
        * `0000_seg.png`
        * `0000.json`
        * ...data files...

`meta.json`:
```json
{
  "author": "theo@chemel.net",
  "date": "2012-04-23T18:25:43.511Z",
  "type": "segmentation",
  "md5": "49f68a5c8493ec2c0bf489821c21fc3b"
}
```

`splits.json`:
```json
{
  "splits": {
    "train": ["0000", "0001", ...],
    "val": ["0009", ...],
    "test": ["0010", ...]
  }
}
```

`classes.json`:
```json
{
  "classes": [
    {
      "id": "torpedo_22_bootlegger"
    },
    {
      "id": "torpedo_22_gman"
    }
  ]
}
```

`0000.png`: the color image. An RGB8 PNG.

`0000_seg.png`: the single-channel segmentation image. `255` for unknown, `x` for object index `x`. A GRAY8 PNG.

`0000.json`:
```json
{
  "objects": [
    {
      "class_id": "torpedo_22_bootlegger",
      "y": 0.1,
      "x": 0.2,
      "h": 0.3,
      "w": 0.3
    },
    {
      "class_id": "torpedo_22_gman",
      "y": 0.7,
      "x": 0.8,
      "h": 0.4,
      "w": 0.4
    }
  ]
}
```