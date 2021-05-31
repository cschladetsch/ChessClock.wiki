# Render

Rendering is [scene](Scene) basead, and uses the idea of [objects](Object) on [layers](Layer).

Each object has a [transform](Transform), and each transform has a set of `child` transforms, forming a hierarchy.

Objects are rendered by traversing the tree breadth-first, one layer after another.
