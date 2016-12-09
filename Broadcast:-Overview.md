Broadcast is a new service for Kumo that enables teachers and instructors to easily distribute cloud-based files to their students. Broadcast addresses a common problem: instructors need to get digital course files into the hands of their students, and this can end up consuming much of a class period.

## How Does Broadcast Work?

Instructors launch Broadcast from within their LMS course. They will select a payload to distribute such as a Box folder. Broadcast will then send a copy of that payload to every member of the course roster. View step-by-step instructions for using Broadcast as an instructor.

Broadcast has been developed as an LTI application that can be easily added to a learning management system (LMS) as a 3rd-party tool.

## Supported Services

The following 3rd-party services are currently supported by Broadcast:

### Learning Management System (LMS) Platforms:

* Canvas 

### Storage Platforms

* Box (Enterprise)
* Local File Storage

## Configuring Broadcast

* Instructions for configuring [Broadcast with *Canvas*](https://github.com/indiana-university/kumo/wiki/Broadcast-Setup:-Portal#canvas)
* Instructions for configuring [Broadcast with *Box*](https://github.com/indiana-university/kumo/wiki/Broadcast-Setup:-Portal#box)
* Instructions for configuring [Broadcast with *Local File Servers*](https://github.com/indiana-university/kumo/wiki/Broadcast-Setup:-Agent)

## Planned Support for Additional Learning Management Systems

Broadcast requires access to a course's roster, and prior to version 2.0 of the LTI specification there was no standard way to access this information. Fortunately, LTI 2.0 does support a common interface for accessing roster information. We anticipate that we can add support for an LMS when it adopts LTI 2.0.

## Planned Support for Additional Storage Platforms

Broadcast requires enterprise/domain-wide elevated privileges in order to distribute files. Box, Google Drive, and (possibly) OneDrive for Business are the only storage providers known to us that support this kind of privilege elevation, and we do plan to develop support for these platforms. If you know of other providers that might work with Broadcast, let us know by [opening an issue](https://github.com/indiana-university/kumo/issues) or contacting kumo@iu.edu.