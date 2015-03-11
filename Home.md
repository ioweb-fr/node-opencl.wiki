# API

Here is the full Node-OpenCL API. As it should correspond as much as possible to the original OpenCL specifications, we are not providing a documentation for each functions.

## Context

- createContext:Context(properties:[number], devices:[Device], callback:Function, errorCallback:Function)
- createContextFromType:Context(properties:[number], deviceType:[number])
- retainContext:void(ctx:Context)
- releaseContext:void(ctx:Context)
- getContextInfo:any(ctx:Context, param:number)

## CommandQueue

## Device

## Event

## Kernel

## MemObject

## Pipe

## Platform

## Program

## Sampler