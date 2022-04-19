WidgetSliderThis example requires knowledge about the package's external control feature. <br>
Please first refer to [External Control](https://github.com/anonistas/widget_slider/wiki/External-Control) article.

---

**Note: here is the full code implementation of article -> [example/bubble_cards_example.dart](https://github.com/anonistas/widget_slider/blob/main/example/bubble_cards_example.dart)**

---

1. Let's first create the controller of `WidgetSlider`.
```dart
final controller = SliderController();
```

2. Then generate a list of indexes for bubble cards.
```dart
final indexes = List.generate(10, (index) => index+1);
```

3. And finally put everything into the widget.

<img width=400 align=right src="https://user-images.githubusercontent.com/59066341/163926886-e9cc640f-624a-49ff-9662-b3824f53f07a.gif">

```dart
WidgetSlider(
  controller: controller,
  itemCount: indexes .length,
  onMove: (i) {/*...*/},
  itemBuilder: (context, index, activeIndex) {
    return CupertinoButton(
      padding: EdgeInsets.zero,
      onPressed: () async {
        if (index == activeIndex) return;
        await controller.moveTo?.call(index);
      },
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 300),
        decoration: BoxDecoration(
          color: index == activeIndex ? Colors.green : Colors.red,
          shape: BoxShape.circle,
          border: index == activeIndex
              ? Border.all(color: Colors.white, width: 3)
              : null,
        ),
        child: Center(
          child: Text(
            indexes[index].toString(),
            style: const TextStyle(
              fontWeight: FontWeight.bold,
              color: Colors.white,
            ),
          ),
        ),
      ),
    );
  },
);
```


<!--
https://user-images.githubusercontent.com/59066341/163729803-9cb23ec7-0f70-4ecc-be42-22fb68f5d18f.mov)
-->