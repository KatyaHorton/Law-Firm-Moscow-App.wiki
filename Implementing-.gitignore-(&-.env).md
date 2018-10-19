## How To Use Gitignore To Ignore A File Or Folder.

Used [video of Max Goodridge](https://www.youtube.com/watch?v=f3yQu7YepuE) as tutorial material.

Note: GitIgnore does not delete files. It stops tracking them. So we don't need to commit them at all.

**Step 1.** 

To create ```.gitignore``` file. Use only file extension without a name.

In Terminal run: 

```
touch .gitignore
```

**Step 2.** 

Add the file extention you want to ignore to ```.gitignore```

```
*.someFileExtention
```


**Step 3.** 

Check if files are added to "ignore" (removed) by running: 

```
git status
```


**Step 4.** 

Note that if you run ```ls -a``` you can see all the files in folders. 


**Step 5.** 
If you want to ignore folder (not for files or siblings), type in ```.gitignore```

```
fooolderName/
```

and that commend will ignore the folder named ```fooolderName```



************



## How To Use Note Environmental Variables (.env)

Used [video of Dev Coffee](https://www.youtube.com/watch?v=zDup0I2VGmk) as tutorial material.

*********


To access env vars at Heroku use that tutorial: [](https://devcenter.heroku.com/articles/config-vars)



