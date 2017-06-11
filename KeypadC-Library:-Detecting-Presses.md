Handling key detection properly is a major requirement for a lot of programs. Detecting a hold can be rather straight forward, but things like a press, release, can sometimes be rather confusing at first. This page provides some example code on how to handle the different cases.

### Detecting a press

When a key is first pressed, we only want to trigger on that event.
The following code sets up a simple rising edge detector to catch this.

```c
    bool key, prevkey;
    key = kb_Data[kb_group_1] == kb_2nd;

    if (key && !prevkey) {
        // ...
    }
    prevkey = key;
```

### Detecting a release

When a key is released we only want to trigger on that event.
The following code sets up a simple falling edge detector to catch this.

```c
    bool key, prevkey;
    key = kb_Data[kb_group_1] == kb_2nd;

    if (!key && prevkey) {
        // ...
    }
    prevkey = key;
```