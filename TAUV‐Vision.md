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

`0000.png`: the color image stored as RGB8.

`0000_seg.png`: the single-channel segmentation image stored as GRAY8.
* `255` for unknown
* `x` for object index `x`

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

## `PoseDataset`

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
  "type": "pose",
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

`0000.png`: the color image stored as RGB8.

`0000_seg.png`: the single-channel segmentation image stored as GRAY8.
* `255` for unknown
* `x` for object index `x`

`0000_pose.png`: the three-channel pose image stored as RGB16.
* `65535, 65535, 65535` for unknown
* `round(x / 1000), round(y / 1000), round(z / 1000)` for (x, y, z) position in object frame (m)
* Used to determine if a keypoint is visible or not.
* Compute by converting depth image to camera position map using camera projection matrix, then convert camera position map to object pose map using cam_t_object

`0000.json`:
```json
{
  "has_seg": true,     # does 0000_seg.png exist
  "has_pose": true,    # does 0000_pose.png exist
  "camera": [
    "f_x": 50.0,       # focal length, x
    "f_y": 50.0,       # focal length, y
    "c_x": 320.0,      # center, x
    "c_y": 160.0,      # center, y
    distortion coeffs?
  ],
  "objects": [
    {
      "class_id": "torpedo_22_bootlegger",
      "y": 0.1,        # vertical position of bbox center, normalized from [0, 1]
      "x": 0.2,        # horizontal position of bbox center, normalized from [0, 1]
      "h": 0.3,        # vertical size of bbox, normalized from [0, 1]
      "w": 0.3,        # horizontal size of bbox, normalized from [0, 1]
      "cam_t_object": [1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0]
                       # flattened SE3 transformation matrix from camera frame to object frame
    },
    {
      "class_id": "torpedo_22_gman",
      "y": 0.7,
      "x": 0.8,
      "h": 0.4,
      "w": 0.4,
      "cam_t_object": [1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0]
    }
  ]
}
```