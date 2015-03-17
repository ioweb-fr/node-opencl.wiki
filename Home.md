# Low-level API

Here is the full Node-OpenCL API. As it should correspond as much as possible to the original OpenCL specifications, we are not providing a documentation for each functions.

## Context
```typescript
- createContext:Context(properties:[number], devices:[Device], callback:Function, errorCallback:Function)
- createContextFromType:Context(properties:[number], deviceType:[number])
- retainContext:void(ctx:Context)
- releaseContext:void(ctx:Context)
- getContextInfo:any(ctx:Context, param:number)
```

## CommandQueue

Since all functions from CQ returns an useless error code (as we use exceptions in bad cases), we have changed the original API to have a more JS like behaviour : the event argument is not a reference to a previously created user event, but a boolean. If it is false, it returns nothing; otherwise it returns an already bound event.

```typescript
- createCommandQueue:CommandQueue(ctx:Context, dev:Device, props:Number)
- createCommandQueueWithProperties:CommandQueue(ctx:Context, dev:Device, props:[number])
- retainCommandQueue:void(cq:CommandQueue)
- releaseCommandQueue:void(cq:CommandQueue)
- getCommandQueueInfo:any(cq:CommandQueue, param:number)
- flush:void(cq:CommandQueue)
- finish:void(cq:CommandQueue)
- enqueueReadBuffer:maybeEvent(cq:CommandQueue, buffer:MemObject, blocking:bool, offset:number, size:number, output:JSBuffer, wait_list:[events], ret_event:bool)
- enqueueReadBufferRect:maybeEvent(cq:CommandQueue, buffer:MemObject, blocking:bool, buffer_offset:[number], host_offset:[number], region:[number], buffer_row_pitch:number, buffer_slice_pitch:number, host_row_pitch:number, host_slice_pitch:number, output:JSBuffer, wait_list:[events], ret_event:bool)
- enqueueWriteBuffer:maybeEvent(cq:CommandQueue, buffer:MemObject, blocking:bool, offset:number, size:number, output:JSBuffer, wait_list:[events], ret_event:bool)
- enqueueWriteBufferRect:maybeEvent(cq:CommandQueue, buffer:MemObject, blocking:bool, buffer_offset:[number], host_offset:[number], region:[number], buffer_row_pitch:number, buffer_slice_pitch:number, host_row_pitch:number, host_slice_pitch:number, output:JSBuffer, wait_list:[events], ret_event:bool)
- enqueueFillBuffer:maybeEvent(cq:CommandQueue, buffer:MemObject, pattern:any, offset:number, size:number, wait_list:[events], ret_event:bool)
- enqueueCopyBuffer:maybeEvent(cq:CommandQueue, src_buffer:MemObject, dst_buffer:MemObject, src_offset:number, dst_offset:number, size:number, wait_list:[events], ret_event:bool)
- enqueueCopyBufferRect:maybeEvent(cq:CommandQueue, src_buffer:MemObject, dst_buffer:MemObject, src_offset:number, dst_offset:number, buffer_offset:[number], host_offset:[number], region:[number], buffer_row_pitch:number, buffer_slice_pitch:number, host_row_pitch:number, host_slice_pitch:number, wait_list:[events], ret_event:bool)
- enqueueReadImage:maybeEvent(cq:CommandQueue, image:MemObject, blocking:bool, origin:[number], region:[number], row_pitch:number, slice_pitch:number, output:JSBuffer, wait_list:[events], ret_event:bool)
- enqueueWriteImage:maybeEvent(cq:CommandQueue, image:MemObject, blocking:bool, origin:[number], region:[number], row_pitch:number, slice_pitch:number, output:JSBuffer, wait_list:[events], ret_event:bool)
- enqueueFillImage:maybeEvent(cq:CommandQueue, image:MemObject, color:JSBuffer, origin:[number], region:[number], wait_list:[events], ret_event:bool)
- enqueueCopyImage:maybeEvent(cq:CommandQueue, src_image:MemObject, dst_image:MemObject, src_origin:[number], dst_origin:[number], region:[number], wait_list:[events], ret_event:bool)
- enqueueCopyImageToBuffer:maybeEvent(cq:CommandQueue, src_image:MemObject, dst_buffer:MemObject, src_origin:[number], region:[number], dst_offset:number, wait_list:[events], ret_event:bool)
- enqueueCopyBufferToImage:maybeEvent(cq:CommandQueue, src_buffer:MemObject, dst_image:MemObject, src_offset: number, dst_origin:[number], region:[number], wait_list:[events], ret_event:bool)
- enqueueMigrateMemObjects:maybeEvent(cq:CommandQueue, buffers:[MemObject], flags:number, wait_list:[events], ret_event:bool)
- enqueueNDRangeKernel:maybeEvent(cq:CommandQueue, k:Kernel, work_dim:number, offset:[number], global_work_size:[number], local_work_size:[number], wait_list:[events], ret_event:bool)
- enqueueTask:maybeEvent(cq:CommandQueue, k:Kernel, wait_list:[events], ret_event:bool)
- enqueueMarkerWithWaitList:maybeEvent(cq:CommandQueue, wait_list:[events], ret_event:bool)
- enqueueBarrierWithWaitList:maybeEvent(cq:CommandQueue, wait_list:[events], ret_event:bool)
- enqueueMarker:maybeEvent(cq:CommandQueue, ret_event:bool)
- enqueueWaitForEvents:maybeEvent(cq:CommandQueue, wait_list:[events])
- enqueueBarrier:void(cq:CommandQueue)

- enqueueMapBuffer:{buffer:JSBuffer, event:maybeEvent}(cq:CommandQueue, buf:MemObject, blocking:Boolean, flags:Number, offset:Number, size:Number, wait_list:[events], ret_event:bool)
- enqueueMapImage:{buffer:JSBuffer, event:maybeEvent}(cq:CommandQueue, buf:MemObject, blocking:Boolean, flags:Number, origin:[number], region:[number], row_pitch:number, slice_pitch:number, wait_list:[events], ret_event:bool)
- enqueueUnmapMemObject:maybeEvent(cq:CommandQueue, buf:MemObject, ptr:JSBuffer, wait_list:[events], ret_event:bool)
```

## Device

```typescript
- getDevicesIDs:[Device](p:Platform, type:number)
- getDeviceInfo:any(d:Device, param:number)
- createSubDevices:[Device](d:Device, props:[number])
```

## Event

```typescript
- waitForEvents:void(evs:[Event])
- getEventInfo:any(e:Event, param:number)
- createUserEvent:Event(ctx:Context)
- retainEvent:void(e:Event)
- releaseEvent:void(e:Event)
- setUserEventStatus:void(e:Event, status:number)
- getEventProfilingInfo:any(e:Event, param:number)
- setEventCallback:void(e:Event, status_type:number, handle:Function, userData:Object)
```

## Kernel

Since providing a size is quite weird in JS, ```setKernelArg``` takes a string as argument for type (it should be the same type as in your CL program).

```typescript
- createKernel:Kernel(p:Program, kernel_name:string)
- createKernelsInProgram:Kernel(p:Program)
- retainKernel:void(k:Kernel)
- releaseKernel:void(k:Kernel)
- setKernelArg:void(k:Kernel, index:number, type:string, value:any)
- getKernelInfo:any(k:Kernel, param:number)
- getKernelArgInfo:any(k:Kernel, idx:number, param:number)
- getKernelWorkgroupInfo:any(k:Kernel, d:Device, param:number)
```

## MemObject

```typescript
- createBuffer:MemObject(ctx:Context, flags:number, size:number, host_pointer:JSBuffer)
- createSubBuffer:MemObject(b:MemObject, flags:number, create_type:number, create_info:Object)
- createImage:MemObject(ctx:Context, flags:number, image_format:Object, image_desc:Object, host_ptr:JSBuffer)
- createImage2D:MemObject(ctx:Context, flags:number, image_format:Object, width:number, height:number, row_pitch:number, host_ptr:JSBuffer)
- retainMemObject:void(mo:MemObject)
- releaseMemObject:void(mo:MemObject)
- getSupportedImageFormats:[Object](ctx:Context, flags:number, image_type:number)
- getMemObjInfo:any(mo:MemObject, param:number)
- getImageInfo:any(image:MemObject, param:number)
```

## Pipe

```typescript
- createPipe:MemObject(ctx:Context, flags:number, size:number, qty:number)
- getPipeInfo:any(pipe:MemObject, param:number)
```

## Platform

```typescript
- getPlatformIDs:[Platform]()
- getPlatformInfo:any(p:Platform, param:number)
```

## Program

```typescript
- createProgramWithSource:Program(ctx:Context, src:string)
- createProgramWithBinaries:Program(ctx:Context, devices:[Device], binaries:[ProgramBinary])
- createProgramWithBuiltinKernels:Program(ctx:Context, devices:[Device], kernels:[String])
- retainProgram(p:Program)
- releaseProgram(p:Program)
- buildProgram(p:Program, devices:[Device], options:string, callback:Function)
- compileProgram(p:Program, devices:[Device], options:string, headers:[Program], names:[string], callback:Function)
- linkProgram(p:Program, devices:[Device], options:string, input_programs:[Program], callback: Function)
- unloadPlatformCompiler(p:Platform)
- getProgramInfo(p:Program, param:number)
- getProgramBuildInfo(p:Program, d:Device, param:number)
```

## Sampler

```typescript
- createSampler:Sampler(ctx:Context, norm:bool, addressing_mode:number, filter_mode:number)
- createSamplerWithProperties:Sampler(ctx:Context, props:[number])
- retainSampler:void(s:Sampler)
- releaseSampler:void(s:Sampler)
- getSamplerInfo:any(s:Sampler, param:number)
```

## SVM

```typescript
- SVMAlloc:JSBuffer(ctx:Context, flags:Number, size:Number, alignment:Number)
- SVMFree:void(ctx:Context, ptr:JSBuffer)
- enqueueSVMFree:maybeEvent(cq:CommandQueue, ptrs:[JSBuffer], wait_list:[events], ret_event:bool)
- enqueueSVMMemcpy:maybeEvent(cq:CommandQueue, blocking:bool, src:JSBuffer, dst:JSBuffer, size:Number, wait_list:[events], ret_event:bool)
- enqueueSVMMemFill:maybeEvent(cq:CommandQueue, buf:JSBuffer, dst:JSBuffer, size:Number, wait_list:[events], ret_event:bool)
- enqueueSVMMap:maybeEvent(cq:CommandQueue, blocking:bool, flags:Number, ptr:JSBuffer, wait_list:[events], ret_event:bool)
- enqueueSVMUnmap:maybeEvent(cq:CommandQueue, ptr:JSBuffer, wait_list:[events], ret_event:bool)
```