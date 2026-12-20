---
title: Home
nav_order: 1
layout: default
---

![RUN-EU MOOC Digital Literacy: learning portfolio by Telmo Miguel-Medina](assets/banner.svg)

# Digital Literacy Portfolio

This is my learning portfolio for the **MOOC Digital Literacy**. It brings together the tasks, products and evaluations from the nine modules, and it is my final submission for the course.

## Modules

<table>
<thead><tr><th>Module</th><th>Completed</th></tr></thead>
<tbody>
{% assign modules = site.html_pages | where: "layout", "module" | sort: "module" %}{% for m in modules %}<tr><td><a href="{{ m.url | relative_url }}">{{ m.title }}</a></td><td>{% include module_count.html module=m.module %}</td></tr>
{% endfor %}</tbody>
</table>

The count includes tasks, guidance activities and the evaluation of each module. Optional tasks are left out.

## How to read it

Each task page opens with the original assignment, folded, followed by my answer. Each module ends with an evaluation of what I learned and how it fits my professional context. The [final reflection](final-reflection.md) connects all the work with the learning outcomes of the course.

## Author

**Telmo Miguel-Medina** · [ORCID](https://orcid.org/0009-0004-0654-6650) · [GitHub](https://github.com/telmomm)
