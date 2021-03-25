Vertex Result (Variables that get passed from vertex to vertex) ::
    vertex_result(vertex_argv=NULL, edge_argv=NULL)

Create vertex_result

>>> vr = topylogic.vertex_result(vertex_arg, edge_arg)

Set vertex_argv

>>> vr.set_vertex_argv(arg)

Set edge_argv

>>> vr.set_edge_argv(arg)

Destroy (If used in graph, shouldn't be needed)

>>> vr.destroy()