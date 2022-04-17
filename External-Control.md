**To control the slider from outside of itself, you have to create an instance of `SlideController`.**
```dart
final slideController = SlideController(
  curve: Curves.easeOut,                // optional 
  duration: const Duration(seconds: 1), // optional
);
````

**Then pass it to the actual `WidgetSlider` widget.**
```dart
WidgetSlider(
  controller: slideController,
  itemCount: questions.length,
  itemBuilder: (context, index, activeIndex) {
    return Card(...);
  }
 // ...
)
```

**Now, you can call its functionalities.**

- `moveTo` _takes an integer index which represents the index of item you wanna move_.
```dart
slideController.moveTo?.call(3);
```

- `moveToNext` _moves to next item_.
```dart
slideController.moveToNext?.call();
```

- `moveToPrevious` _moves to previous item_.
```dart
slideController.moveToPrevious?.call();
```



