![image](https://user-images.githubusercontent.com/4479171/184905979-d94bb806-36c3-4a25-9053-f27928a2b32a.png)

## Creating a new `feature` branch
```
git clone https://github.com/application-research/estuary.git
git checkout dev 
git checkout -b feat/feature1
```

## Creating a new `hotfix` branch
```
git clone https://github.com/application-research/estuary.git
git checkout hotfixes 
git checkout -b fix/error-found
```

## Creating a tag
```
git clone https://github.com/application-research/estuary.git
git checkout master
git tag vx.x.x
git push origin vx.x.x
```
