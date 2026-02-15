Welcome to the kigo-gui-framework18 wiki! Kigo is a wonderful GUI library with many features that, I think, make it desktop class. But lets rundown the basics, shall we?
1. Initializing an app in it. 
To initialize, we need to type in this code:

def main():
    app = App(
        title="Kigo v1.8 – Skins Demo",
        size=(1100, 650),
        physics="No",
    )
In the initialization, we can customize the title and size as much as we want.
physics=no
Starting in v1.4, you could toggle physics to be on or not. This could be applied to Qt widgets. physics=no says we don't need physics, and physics=yes indicates that we do.
2.Applying a skin (requires v1.8 or later)
We can apply a skin with this code:
SkinManager.apply("neon" window=app.root)
Kigo ships with 3 skins, neon, glass, and retro. You can change your skin by replacing the name for example if you want glass/retro, you could do 
SkinManager.apply("glass" window=app.root) for glass
SkinManager.apply("retro" window=app.root) for the retro skin.
Bye!