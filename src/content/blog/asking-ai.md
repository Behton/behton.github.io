---
title: "How to ask AI better coding questions"
category: AI
description: "Start with a small example that shows the problem."
pubDate: 2026-12-28
---

Compare two questions. The first is “Why isn’t sorting working in JavaScript?” The second adds three numbers.

> When I run `[2, 10, 1].sort()` in JavaScript, I get 1, 10, 2. I expected 1, 2, 10. Can you explain that order and show me the smallest change that would fix it?

The second question makes it clear what “working” means. By default, JavaScript sorts these values by comparing their string representations. That’s why “10” comes before “2”. To sort numbers in ascending order, pass a comparison function to `sort` like this: `.sort((a, b) => a - b)`.

## How can you check the answer?

Change the input. Add a negative number, a zero, and a duplicate. For `[2, -3, 10, 0, 2]`, you should get `[-3, 0, 2, 2, 10]`. This quick test lets you check the suggestion for yourself.