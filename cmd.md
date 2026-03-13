python3 export.py --weights best_AdamW_2612.pt --include engine --device 0 --half --data data/coco128_my.yaml

python3 detect.py --weights yolov5n.engine  --device 0 --half --data data/coco128_my.yaml

v4l2-ctl -d /dev/video1 -c exposure_auto=1 -c exposure_auto_priority=1 -c exposure_absolute=156
