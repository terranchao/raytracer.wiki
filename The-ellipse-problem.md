At one point, my 2D projection of a sphere looked like an ellipse, instead of a circle:

<img src="https://github.com/terranchao/raytracer/assets/5587757/37972863-81ec-470f-94fb-db7ccf931663" width="512"></img>

My pixel-to-ray formula, at the time, looked like this:
```cpp
const Vec3 ray{
    ((pixel_x+0.5f)/SCREEN_WIDTH_HALF-1.f)*ASPECT_RATIO*tan(FOV/2.f),
    (1.f-(pixel_y+0.5f)/SCREEN_HEIGHT_HALF)*tan(FOV/2.f),
    -1.f
};
```

But we can actually achieve a simpler form by scaling the vector — and we are allowed to scale it because we only care about its direction. By moving some of the terms around, we get to the simplified formula below:
```cpp
const Vec3 ray{
    (pixel_x+0.5f)-SCREEN_WIDTH_HALF,
    SCREEN_HEIGHT_HALF-(pixel_y+0.5f),
    -(float)SCREEN_HEIGHT_HALF/tan(FOV/2.f)
};
```

This has the added benefit of less computation, as well as putting the vector dimensions into pixel/raster space. This seemed to do just what I needed:

<img src="https://github.com/terranchao/raytracer/assets/5587757/7a462303-1af7-4da7-9482-b818d21cbf7b" width="512"></img>
