## Download NginD
Firstly, you need to download NginD. Now the latest version is [V1.0.0](https://github.com/NeilKleistGao/NginD/releases/tag/v1.0.0).
Your NginD's directory may look like this:

![Screenshot from 2021-09-28 21-43-52.png](https://i.loli.net/2021/09/28/8vTASgaKo7y1rpw.png)

## Create Your Project
You need to change your work directory into NginD/tools. If you are using Windows, you should install git-shell or Cygwin in order to run Linux shell files. 

Run `create.sh` like this:

![Screenshot from 2021-09-28 21-48-01.png](https://i.loli.net/2021/09/28/5TPfU2RKENdo9uL.png)

You should provide your project's name and path:

![Screenshot from 2021-09-28 21-50-18.png](https://i.loli.net/2021/09/28/lCwh8ijIXKs1vk2.png)

And you can find your project folder!

## Compile and Run Your Game
To compile the project, you should make sure your cmake can work perfectly. We suggest that you use CLion to manage your projects:

![Screenshot from 2021-09-28 21-53-06.png](https://i.loli.net/2021/09/28/xOFkTivShsfCtV6.png)

Of course, you can use other IDE, such as VS Code or Visual Studio. There are also some plugins to support cmake on these platforms.

Now you can easily compile the whole project and run it:

![Screenshot from 2021-09-28 21-56-37.png](https://i.loli.net/2021/09/28/OIGCRmg5y81XE3i.png)

## Import Resources
We need some image resources to build a flappy bird game.

You can find resources here: [Flappy Bird](https://www.spriters-resource.com/mobile/flappybird/).

After downloading, you can put them in the directory `resources/images`.

Now we can just simply modify some configuration files and we can see a different view.

Open `resources/config/global_settings.json`, and modify like this:
```json
{
  "window-width": 600,
  "window-height": 800,
  "resolution-width": 600,
  "resolution-height": 800,
  "adaptation-tactic": "FIXED_HEIGHT",
  "window-title": "Flappy Bird",
  "window-full-screen": false,
  "enable-visual-debug": true,
  "window-icon": "bird.png",
  "max-frame-rate": 60,
  "welcome-world": "welcome"
}
```

You can also modify your welcome world file:
```json
{
    "world-name": "welcome",
    "background-color": "#000000FF",
    "size": {
      "width": 600,
      "height": 800
    },
    "camera": {
      "x": 300,
      "y": 400
    },
    "children": [
      {
        "id": 1,
        "name": "title",
        "position": {
          "x": 300,
          "y": 700
        },
        "scale": {
          "x": 1,
          "y": 1
        },
        "rotate": 0,
        "z-order": 0,
        "components": [
          {
            "type": "Label",
            "name": "Label",
            "font": "manaspc.ttf",
            "size": 36,
            "text": "Flappy Bird",
            "color": "#FFFFFFFF",
            "alignment": 2
          }
        ]
      },
      {
        "id": 2,
        "name": "icon",
        "position": {
          "x": 300,
          "y": 400
        },
        "scale": {
          "x": 2,
          "y": 2
        },
        "rotate": 0,
        "z-order": 0,
        "components": [
          {
            "type": "Sprite",
            "name": "Sprite",
            "filename": "bird.png",
            "shader": "sprite",
            "boundary": {
              "left-bottom": {
                "x": 0,
                "y": 0
              },
              "right-up": {
                "x": 48,
                "y": 48
              }
            },
            "color": "#FFFFFFFF"
          }
        ]
      }
    ],
    "components": [
    ]
 }
```

Remember to copy all resource files to `bin/resources`. Run it again, you may see a scene like this:

![Screenshot from 2021-09-28 22-20-33.png](https://i.loli.net/2021/09/28/wUtdCB7j4JHVQsT.png)

Congratulations! Your project can run correctly!