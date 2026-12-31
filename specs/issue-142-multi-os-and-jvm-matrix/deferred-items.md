# Deferred Items

## Dashboard pipeline visualisation

**Deferred:** Visual pipeline view in the dashboard — SVG lines between squares showing levels, runner-slot DAGs, and hybrid (matrix-expanded levels alongside regular level jobs). Simple node-and-edge diagram, not a full graphing library.
Type: issue
Repo: mdproctor/overunity
Filed: yes | mdproctor/overunity#171

This surfaced during design of the matrix feature because matrix-expanded levels and DAG runner-slots create a more complex pipeline topology that the current dashboard doesn't represent visually.
