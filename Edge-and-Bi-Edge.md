Edge ::
    edge(vertex from, vertex to, edge_function, glbl = NULL)

Edge Function (vertex_to_shared_var is NULL in modes SWITCH and NONE)

>>> def edge_function(id, result_edge, edge_glbl, vertex_from_shared_var, vertex_to_shared_var)
        #Do something
        #Modify edge_glbl
        return boolean, edge_glbl

Create edge

>>> e = topylogic.edge(vertex1, vertex2, edge_function, vars)

Modify edge

>>> e.modify_edge(another_edge_function, new_vars)

Change the function

>>> e.set_f(another_edge_function)

Change the glbl vars

>>> e.set_glbl(new_vars)

Destroy (Shouldn't be needed)

>>> e.destroy()

