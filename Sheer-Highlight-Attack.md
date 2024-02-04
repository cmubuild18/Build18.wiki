# Sheer Highlight Attack

### Mecanum wheel reconnaissance drone used to follow reflective vest wearing individual with depth detection avoidance. 

![Sheer Highlight Attack](https://github.com/cmubuild18/Build18/assets/130887730/dceafd28-a0fa-4237-9b88-a67e86843507)

The purpose of this project was originally to create a two wheel recon drone that could detect objects and follow a person around unhindered. We then changed our design to be a four wheel mecanum robot which would allow for more space in the center for components and side to side movement and drifting capabilities. Our design then changed again when one of our encoders was broken so instead of a motor controller/ROS system, we switched to using a FeatherWing and just the Jetson Nano. Our robot uses an algorithm to detect someone wearing a bright fluorescent vest by first masking an image based off of a lower/higher threshold of some highlight color, then gray scaling it, then running cv2 contours to grab what remains and get the maximum size in a bounding box and then adjust for the height and width of the target. Overall there were many design changes and tribulations we had to overcome, resulting in almost every night late in Techspark and Robo Club, but even if it doesn't do all its intended goals perfectly, we, as a team, are very proud of what we created. 


## Team Members

| Team Member | Photo |
|-------------|-------|
| Zoe White | ![Team Member Photo](https://drive.google.com/open?id=1w_GhwSXkZ_p4gtuuawMkH-_XEyjov3ur) |
| Ruslana Fogler | ![Team Member Photo](https://drive.google.com/open?id=12VManHkGSfZhmzpeEqnM44YxOSwX9Qd8) |
| Melinda Chen | ![Team Member Photo](https://drive.google.com/open?id=1n-SRhIR3YA3XkJKhhlMP6PQEG4kvW3tg) |
## Photos

https://drive.google.com/file/d/1y_CzkJBy6fhaACkSnaeuPHBXe2rSf2fc/view?usp=drive_link
## Parts

| Part                                                                                    | Unit Price | Quantity                       | Cost    |                                          | Needs to be Ordered through Build18? (Y/N) | Part Link                                                         |
|-----------------------------------------------------------------------------------------|------------|--------------------------------|---------|------------------------------------------|--------------------------------------------|-------------------------------------------------------------------|
| Jetson Nano Binocular Kit -- comes with Jetson Nano, IMX waveshare camera, other cables | 235.99     | 1                              | 235.99  |                                          | Y                                          | https://www.waveshare.com/jetson-nano-developer-kit-package-d.htm |
|                                                                                         |            |                                |         |                                          |                                            |                                                                   |
| Wifi USB Adaptor                                                                        | 12.99      | 1                              | 12.99   |                                          | Y                                          | https://www.sparkfun.com/products/22824                           |
| Motor Controller Board                                                                  | 24.15      | 1                              | 24.15   |                                          | Y                                          | https://a.co/d/f2aRVYT                                            |
| Highlight Vest                                                                          | 9.95       | 1                              | 9.95    |                                          |                                            | https://a.co/d/7JQJMZ0                                            |
| LCD SCREEEEN                                                                            |            |                                | 46.32   |                                          | Y                                          | https://a.co/d/9fPyy1l                                            |
| Mecanum Wheel Kit                                                                       | 89.99      | 1                              | 89.99   |                                          | Y                                          | https://a.co/d/3pFRC5h                                            |
| Lithium Battery                                                                         | 14         | 1                              | 14      | (find this somewhere other than amazon?) | Y                                          | https://a.co/d/eqILBtG                                            |
| RGB strips                                                                              | 17.95      | 1                              | 17.95   |                                          | Y                                          | https://www.adafruit.com/product/2828                             |
| 3d print camera/nano mount                                                              |            |                                |         |                                          | N                                          |                                                                   |
|                                                                                         |            |                                |         |                                          |                                            |                                                                   |
|                                                                                         |            | Total Cost:                    | 451.34  |                                          |                                            |                                                                   |
|                                                                                         |            | Remaining Budget:(out of $300) | -151.34 |                                          |                                            |                                                                   |