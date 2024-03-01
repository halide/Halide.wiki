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
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>fuse()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>serial()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>parallel()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>vectorize()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>unroll()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>partition()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>never_partition()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>always_partition()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>tile()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>reorder()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>rename()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>specialize()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_threads()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_lanes()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_single_thread()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_blocks()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>gpu_tile()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>allow_race_conditions()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>atomic()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>hexagon()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
	<tr>
		<td>prefetch()</td>
		<td>...</td> 
		<td>...</td>
	</tr>
</table>

# Scheduling Techniques

This is meant to be a set of recipes and approaches to use when scheduling Halide pipelines. Several of these methods are covered in the [`tutorials`](http://halide-lang.org/tutorials/tutorial_introduction.html).

... TBD ...