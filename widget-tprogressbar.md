TProgressBar
============

TProgressBar implements a simple progress bar widget that visualizes the completion status of a task.

Screenshots
-----------

![progressbar_1](uploads/52e530985dbe9be6659b6e5702bdc774/progressbar_1.png)

Usage
-----

TProgressBar can be used to display progress for:
* File operations (uploads, downloads, copies)
* Long-running computations
* Installation or setup processes
* Any task with measurable progress

Examples
--------

**Basic usage:**
```Java
TProgressBar progressBar = addProgressBar(x, y, width, 0);
progressBar.setValue(50); // Set to 50%
```

**Updating progress in a loop:**
```Java
TProgressBar progressBar = addProgressBar(10, 5, 40, 0);

// Update progress as work completes
for (int i = 0; i <= 100; i++) {
    progressBar.setValue(i);
    // Do work...
    getApplication().doRepaint();
}
```

**Setting min and max values:**
```Java
TProgressBar progressBar = addProgressBar(10, 5, 40, 0);
progressBar.setMinValue(0);
progressBar.setMaxValue(1000);
progressBar.setValue(350); // 35% complete
```

API
---

[TProgressBar API](/TProgressBar.html)
