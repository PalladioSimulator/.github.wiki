# Palladio Release script example
This is a simple example of releasing a new Palladio version with help of the [Palladio Release script](TODO_ADD_LINK) A detailed overview of the Palladio Release script and its usage is provided in [Palladio Release script Docu](TODO_ADD_LINK).

### 1. Clone every Repository with the nightly-build topic

```
clone nightly-build
```

### 2. Update from version 5.3.0 to a new Palladio version 5.3.1

```
update 5.3.0 5.3.1
```

### 3. Create a new release branch release_5.3.1

```
branch nightly-build release_5.3.1 true
```

### 4. Commit and push the new Palladio version to the new branch

```
push Update version for 5.3.1 release
```

### 5. Run the nightly workflow with the new branch and get everything working

### 6. Disable branch protection for easy merging

```
protection off
```

### 7. Merge everything by yourself or by using the *"command"* command to execute a custom command

### 8. Enable branch protection

```
protection on
```

### 9. Tag the last commit as releases/5.3.1

```
tag releases/5.3.1
```