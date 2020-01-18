**NOTE:** This section is dedicated to explain people that uses version 1.x of Modele some changes, if you are newcomer, feel free to jump this.

# After all, what changes?

The priority for the second version of Modele was to make it as easy and lean as possible. Many development improvements have been made, such as packaging replacement, building improvements, package.json, testing and code simplification.

With that, proudly, Modele saw a 10x reduction in the package size:

- Model *(1.1.1)*: ~28.9kB (gzip + min)
- Model *(2.0.0)*: **~2.8kB** (gzip + min)

## No more dependencies

This was also possible, thanks to the removal of all direct dependencies from the package. On the one hand, the developer must add for himself, for example, axios to his project. However, this brings a gain in control of the package.

## State control vs Object simplicity

One of the concerns of the first version, was the control of the state of each property. In short, every change in a property was watched. For that, each `set` and `get` was rewritten, and changes were analyzed one by one. This brought some negative points, as it was not known what was the depth to be analyzed for each property and also, it was a calculation that you would need at specific times, not everywhere you would use the Model. For this reason, Model 2 no longer controls changes to properties. Thus, the instances of your models are pure javascript objects.

(...)
