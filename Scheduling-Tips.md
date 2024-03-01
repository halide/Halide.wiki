The following table outlines all the scheduling directives that can be combined and applied to a pipeline stage:

<table>
	<tr>
		<th>Scheduling Directive</th>
		<th>Description</th> 
		<th>Typical Usage</th>
	</tr>
	<tr>
		<td>compute_root()</td>
		<td>Compute all of this function once ahead of time.  Equivalent to `compute_at(LoopLevel::root())`</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>compute_at()</td>
		<td>Schedule a function to be computed within the iteration over a given LoopLevel.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>compute_with()</td>
		<td>Schedule the iteration over this stage to be fused with another stage 's' from outermost loop to a given LoopLevel.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>memoize()</td>
		<td>Cache a computed version of this function across invocations of the Func.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>async()</td>
		<td>Produce this Func asynchronously in a separate thread.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>split()</td>
		<td>Split a dimension into inner and outer sub-dimensions with the given names, where the inner dimension iterates from 0 to factor-1. </td> 
		<td>...</td>
	</tr>
	<tr>
		<td>fuse()</td>
		<td>Join two dimensions into a single fused dimension. The fused dimension covers the product of the extents of the inner and outer dimensions given.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>serial()</td>
		<td>Mark a dimension to be traversed serially. This is the default.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>parallel()</td>
		<td>Mark a dimension to be traversed in parallel</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>vectorize()</td>
		<td>Mark a dimension to be computed all-at-once as a single vector. The dimension should have constant extent - e.g. because it is the inner dimension following a split by a constant factor.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>unroll()</td>
		<td>Mark a dimension to be completely unrolled. The dimension should have constant extent - e.g. because it is the inner dimension following a split by a constant factor.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>partition()</td>
		<td>Set the loop partition policy. Loop partitioning can be useful to optimize boundary conditions (such as clamp_edge). Loop partitioning splits a for loop into three for loops: a prologue, a steady-state, and an epilogue. The default policy is Auto. </td> 
		<td>...</td>
	</tr>
	<tr>
		<td>never_partition()</td>
		<td>Set the loop partition policy to Never for some number of Vars and RVars.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>always_partition()</td>
		<td>Set the loop partition policy to Always for a vector of Vars and RVars. </td> 
		<td>...</td>
	</tr>
        <tr>
                <td>bound()</td>
                <td>Statically declare that the range over which a function should be evaluated is given by the second and third arguments. This can let Halide perform some optimizations. </td>
        </tr>
	<tr>
		<td>tile()</td>
		<td>Split two dimensions at once by the given factors, and then reorder the resulting dimensions to be xi, yi, xo, yo from innermost outwards. This gives a tiled traversal. */</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>reorder()</td>
		<td>Reorder variables to have the given nesting order, from innermost out</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>rename()</td>
		<td>Rename a dimension. Equivalent to split with a inner size of one.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>atomic()</td>
		<td>Issue atomic updates for this Func. This allows parallelization on associative RVars.</td> 
		<td>...</td>
	</tr> 
	<tr>
		<td>specialize()</td>
		<td>Specialize a Func. This creates a special-case version of the Func where the given condition is true. The most effective conditions are those of the form param == value, and boolean Params.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_threads()</td>
		<td>Tell Halide that the following dimensions correspond to GPU thread indices. This is useful if you compute a producer function within the block indices of a consumer function, and want to control how that function's dimensions map to GPU threads. If the selected target is not an appropriate GPU, this just marks those dimensions as parallel.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_lanes()</td>
		<td>The given dimension corresponds to the lanes in a GPU warp. GPU warp lanes are distinguished from GPU threads by the fact that all warp lanes run together in lockstep, which permits lightweight communication of data from one lane to another.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_single_thread()</td>
		<td>Tell Halide to run this stage using a single gpu thread and block. This is not an efficient use of your GPU, but it can be useful to avoid copy-back for intermediate update stages that touch a very small part of your Func.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_blocks()</td>
		<td>Tell Halide that the following dimensions correspond to GPU block indices. This is useful for scheduling stages that will run serially within each GPU block. If the selected target is not ptx, this just marks those dimensions as parallel. </td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu()</td>
		<td>Tell Halide that the following dimensions correspond to GPU block indices and thread indices. If the selected target is not ptx, these just mark the given dimensions as parallel. The dimensions are consumed by this call, so do all other unrolling, reordering, etc first.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_tile()</td>
		<td>Short-hand for tiling a domain and mapping the tile indices to GPU block indices and the coordinates within each tile to GPU thread indices. Consumes the variables given, so do all other scheduling first.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>allow_race_conditions()</td>
		<td>Specify that race conditions are permitted for this Func, which enables parallelizing over RVars even when Halide cannot prove that it is safe to do so. Use this with great caution, and only if you can prove to yourself that this is safe, as it may result in a non-deterministic routine that returns different values at different times or on different machines.</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>hexagon()</td>
		<td>Schedule for execution on Hexagon. When a loop is marked with Hexagon, that loop is executed on a Hexagon DSP. </td>
		<td>...</td>
	</tr>
	<tr>
		<td>prefetch()</td>
		<td>Prefetch data written to or read from a Func or an ImageParam by a subsequent loop iteration, at an optionally specified iteration offset.</td> 
		<td>...</td>
	</tr>
</table>

# Scheduling Techniques

This is meant to be a set of recipes and approaches to use when scheduling Halide pipelines. Several of these methods are covered in the [`tutorials`](http://halide-lang.org/tutorials/tutorial_introduction.html).

... TBD ...