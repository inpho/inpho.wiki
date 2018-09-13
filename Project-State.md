This page is dedicated to organizing the loose ends of the InPhO Project, and an attempt at crystalizing a narrative for an NEH ODH Sustainability Grant.

# Software Rot

## Developer Tools and Antiquated Packages
**HIGH PRIORITY** Add Docker environment to easily install inpho package and deploy inphosite

Upgrade SQLAlchemy. Using v0.6.9 which is 6 years old as of 2018. Perhaps switch definitions from single `__init__.py` to a few different classes.

Switch from Pylons/Pyramid to Flask. Why? Better support, debug environment, cleaner code from lack of globals. Already have inpho model code separated

## User Evaluations
Currently not highlighted on the page very well. How do we increase engagement?

Might not be fully functional, possibly better ways to suggest items.

Thinker and ternary relations are not well-specified.

Never resolved issues of canonization of facts in the system based on evaluations

# New Features

## Influence Networks
Network diagrams of influence should be easily generatable from current JSON APIs

## New Data Sources
Had procured PhilPapers data source earlier, but not integrated with rest of InPhO. 

- Are there named authority records? Could be tied to thinkers database.
- Are there citation networks? Could be used to boost text mining tied to thinkers, build up influence graph.
- Create alternate taxonomy based on philpapers extracted features?

## Alternate Taxonomies
We don't capitalize on the non-monotonicity enough, nor on the fact that we can use different feedback sets. Showing an "expert" taxonomy and "amateur" taxonomy could be helpful.

## Taxonomy builder interface
Show nodes or concepts on right, drag and drop onto canvas on the left, draw connections between nodes. I saw an example of this type of thing with D3, will try to find example.

# Use Cases
Need to develop for grant narrative