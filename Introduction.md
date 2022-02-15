Draft v1.0.0

# Introduction

Metro BPP is a reference application that functions as a Beckn Provider Platform on a beckn-enabled platform, providing discovery of schedules and ticket information for the scheduled metro services between 2 stations.

The application reads static GTFS data from metro-Open-Data folder and returns catalog of available tickets between stations including the schedule and fare. The Metro BPP takes in the start and end GPS coordinates, finds the closest metro stations to the coordinates and returns ticket information for trips between the them. Current implementation works only for start and end stations within the same trip in the GTFS data. Only the discovery flow (search and on_search) implemented.

## Who is the Metro BPP for?
The Metro BPP can be used as a reference for developers and Product Managers who want to create a BPP for a metro service.

## What does the Metro BPP Contain?
The Metro BPP contains the server-side application which receives search requests from a beckn-enabled network and generates schedule and ticket information between two stations based on the GPS co-ordinates in the search request.