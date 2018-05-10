# Overview

Every serializable field consists of a number of nested fields. When we draw all of them into one line, we have to calculate rectagles for each field. The easiest way is to divide line for equal rects and use them. 

But if we want to get more handy tool, we need to build our layout based on relative sizes.

Base layout system:
- every simple field has two attributes: `weight` and `width`:
  - weight is a relative size of field (default is `1`);
  - width is an additional width in UI units (default is `0`);
- complex field's attribute are sums of their childern:
  - weight is sum of children's weights;
  - width is sum of children's weights plus (children count)*SPACE_WIDTH;

All we need is to recursively go through declared fields and map every field to it's (weight-width) attributes.

In some cases we need to draw something for a number of fields, for example, custom colored background (`[HighlightAttribute]`) for a complex field must be drawn behind all children.

# Old deprecated layout system

Versions before v0.4 implemented old layout system. Every simple field created it's own slice (special structure containing it's width and weight) and added it to a common list. Complex field didn't have own slices and delegates slices creation to children only. On drawing stage all slices was drawn consistently.

# New cool layout system

In v0.4 we've rebuilt the layout system.

Now it is a tree of slices, where every field (both simple or complex) has own slice.