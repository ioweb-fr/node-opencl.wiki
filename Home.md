# API

Here is the full Node-OpenCL API. As it should correspond as much as possible to the original OpenCL specifications, we are not providing a documentation for each functions.

## Context

- createContext:Context(properties:[number], devices:[Device], callback:Function, errorCallback:Function)
- createContextFromType:Context(properties:[number], deviceType:[number])
- retainContext:void(ctx:Context)
- releaseContext:void(ctx:Context)
- getContextInfo:any(ctx:Context, param:number)

## CommandQueue

Since all functions from CQ returns an useless error code (as we use exceptions in bad cases), we have changed the original API to have a more JS like behaviour : the event argument is not a reference to a previously created user event, but a boolean. If it is false, it returns nothing; otherwise it returns an already bound event.

- createCommandQueue:CommandQueue(ctx:Context, dev:Device, props:Number)
- createCommandQueueWithProperties:CommandQueue(ctx:Context, dev:Device, props:[number])
- retainCommandQueue:void(cq:CommandQueue)
- releaseCommandQueue:void(cq:CommandQueue)
- getCommandQueueInfo:any(cq:CommandQueue, param:number)
- flush:void(cq:CommandQueue)
- finish:void(cq:CommandQueue)
- enqueueReadBuffer:maybeEvent(cq:CommandQueue, buffer:MemObject, blockingRead:bool, offset:number, size:number, output:JSBuffer, wait_list:[events], ret_event:bool)
- enqueueReadBufferRect:maybeEvent(cq:CommandQueue, buffer:MemObject, blockingRead:bool, buffer_offset:[number], host_offset:[number], region:[number], buffer_row_pitch:number, buffer_slice_pitch:number, host_row_pitch:number, host_slice_pitch:number, output:JSBuffer, wait_list:[events], ret_event:bool)
## Device

## Event

## Kernel

## MemObject

## Pipe

## Platform

## Program

## Sampler