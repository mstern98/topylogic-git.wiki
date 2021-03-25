Context ::
    topylogic.NONE=0,           ''Start with multiple states. Transition to only one state from each vertex''
    topylogic.NONE_UNSAFE=8     ''Same as NONE but the edge function can access the second vertices shared variables''
    topylogic.SINGLE=1,         ''Start at one vertex and switch to one vertex. No threads''
    topylogic.SWITCH=2,         ''Start with multiple states. Transition to multiple states creating a new thread for each''
    topylogic.SWITCH_UNSAFE=10, ''Same as switch but handles shared variables like NONE_UNSAFE''