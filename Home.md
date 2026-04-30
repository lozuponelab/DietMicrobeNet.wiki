# Developer Notes 

These are general notes for anyone continuing the development and maintenance of DietMicrobeNet.

## Versioning 

The versioning in this repo follows standard conventions **MAJOR.MINOR.BUG (v1.0.11)**

## Updating documention (website)

The [website](https://acolorado1.github.io/DietMicrobeNet/latest/) where all documentation for this repo is located.

### Changing Website Content

This website is built off of several markdown files located in the `/docs-site/` directory. **ONLY** change markdowns in the `docs-site/docs/` directory. 

If you want to add images, add them to the `/img/` directory and then reference them in the other markdown files using `![name of image](img/new_image.png)`.

### Pushing Changes to Github and Deploying 

The website is automatically updated with each new [tag](https://docs.github.com/en/rest/git/tags?apiVersion=2026-03-10) (v#.#.#). Every new tag should be recorded in the `docs-site/docs/CHANGELOG.md` file so that a developer can refernce previous versions.

To do this in your local terminal: 

```
git tag -a v1.0.0 -m "decribe tag (e.g., initial stable release)"      # change version number with each tag, here tag is v1.0.0
git push origin v1.0.0                                                 # make sure to push with tag 
git pull                                                               # this is a preference, but it is recommended
```

**IMPORTANT**: you can push changes in files and new tags at the same time 

```
git add file.py
git commit -m "adding file" 
git tag -a v1.0.0 -m "decribe tag (e.g., initial stable release)"      
git push origin v1.0.0                                
git pull                 
```

