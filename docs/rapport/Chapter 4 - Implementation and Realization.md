# Chapter 4: Implementation and Realization

This chapter describes how the LiDAR Data Manager was implemented, from environment setup to backend services, processing pipelines, and the frontend user interface. The goal is to document the concrete engineering decisions and how they map to the requirements defined earlier in the report.

## 4.1 Development Environment

The implementation relies on a containerized stack so that the processing toolchain is consistent across machines. All services run in Docker containers orchestrated by Docker Compose, and the source code is developed and tested using a standard Python and Node.js toolchain.

### 4.1.1 Hardware Configuration

The reference hardware used for development and functional testing is the following:

```
CPU:     Intel Core i7-10700K (8 cores)
RAM:     32 GB DDR4
Storage: 1 TB SSD
GPU:     NVIDIA RTX 3080 (optional, not required for the backend)
Network: Gigabit Ethernet
```

The processing pipeline is CPU-bound. GPU acceleration is not required for PDAL-based preprocessing, but the GPU can be used for future visualization or machine learning extensions.

### 4.1.2 Software Environment

The following environment versions are used in the implementation:

```
Language:         Python 3.12
Framework:        FastAPI
Database:         MongoDB 6.0
Storage:          MinIO (S3-compatible)
Processing:       PDAL 2.6+ (pdal/pdal container image)
Containerization: Docker and Docker Compose
Version Control:  Git/GitHub
Testing:          pytest
Frontend:         React + Vite (Node.js 20 runtime)
```

### 4.1.3 Tools and Libraries

Backend libraries:
- fastapi, uvicorn, motor (MongoDB async client)
- minio (S3 client), python-multipart (file uploads)
- pyproj (coordinate reprojection), python-jose (JWT)
- numpy (lightweight numeric operations)

Frontend libraries:
- react, react-dom, axios
- leaflet, react-leaflet (map rendering)
- lucide-react (icon set)

Support tooling:
- VS Code for development
- Postman and curl for API checks
- Docker Compose for local orchestration

### 4.1.4 Containerized Services

The Docker Compose configuration defines four services:
- MinIO for object storage (raw and processed buckets)
- MongoDB for metadata persistence
- FastAPI backend (PDAL-enabled runtime)
- React frontend (Vite dev server)

This service separation allows independent scaling and matches production deployment practices, while still enabling a one-command local setup.

## 4.2 Data Preparation

Unlike a machine learning project, data preparation here focuses on ingestion, validation, and spatial normalization rather than training splits. The system handles heterogeneous LAS and LAZ files and standardizes them into a consistent internal representation.

### 4.2.1 Data Collection

Data is supplied by users through the upload endpoint. Files can originate from airborne, terrestrial, or mobile LiDAR surveys and may include different coordinate reference systems. The only strict requirement is that the file is in LAS or LAZ format.

Each upload is stored in the raw object storage bucket using a unique dataset identifier. This identifier is then used to track processing status and generated tiles in MongoDB.

### 4.2.2 Data Preprocessing

Preprocessing is integrated into the backend workflow and involves several steps:
- Extension validation to accept only LAS or LAZ files.
- Metadata extraction using PDAL to obtain point count and bounding boxes.
- Coordinate system detection, using either embedded SRS information or user-provided overrides.
- Reprojection of bounding boxes to WGS84 for map visualization.
- Optional extraction of a geographic boundary polygon for more accurate footprints.

The preprocessing stage produces a complete dataset record in MongoDB before tiling begins. This ensures that the user can see the dataset footprint even while processing is in progress.

### 4.2.3 Data Statistics

The system tracks the following dataset statistics. Values vary by dataset and are computed automatically during processing.

| Metric | Value |
|--------|-------|
| Total datasets uploaded | Dynamic (depends on usage) |
| Raw file size | Stored per dataset (bytes) |
| Total point count | Computed by PDAL per dataset |
| Tile size (meters) | Configurable, default 1000 m |
| Total tiles generated | Computed after tiling |
| Missing values | Not applicable for binary LAS/LAZ |

## 4.3 Core Functionality Implementation

The core system is implemented as a FastAPI backend with a dedicated processing layer and a React frontend. Each component follows a clear responsibility: API routing, storage access, processing, and user interaction.

### 4.3.1 API Layer and Application Lifecycle

The FastAPI application uses a lifespan context to initialize services. At startup, the system:
- Verifies that the PDAL binary is available.
- Ensures MinIO buckets exist for raw and processed data.
- Creates MongoDB indexes for datasets and tiles.

At shutdown, the MongoDB client is closed cleanly. This lifecycle design prevents failures during heavy processing and ensures consistent startup behavior.

### 4.3.2 Object Storage Integration

Large point cloud files are stored in MinIO using streaming uploads. This avoids loading full datasets into memory and keeps the API responsive for concurrent users. The file path stored in MongoDB is the single source of truth for locating the raw file in storage.

Processed outputs are stored in the processed bucket, using a flat path structure:

```
datasets/{dataset_id}/tiles/tile_{x}_{y}.copc.laz
```

This structure makes it easy to locate tiles and avoids deeply nested folders.

### 4.3.3 Metadata Persistence

Two collections are used in MongoDB:
- datasets: upload details, processing state, bounding boxes, and SRS data
- tiles: grid indices, tile bounding boxes, point counts, and object paths

Indexes are created for dataset status and object name, and for tile lookup by dataset and grid coordinates. These indexes support fast listing and spatial filtering for extraction requests.

### 4.3.4 PDAL Processing Layer

All heavy processing is executed using PDAL command line pipelines. The processing layer wraps PDAL and provides reusable methods for:
- pdal info for point count and bounds
- filters.splitter for grid tiling
- writers.copc for COPC conversion
- filters.crop and filters.merge for extraction

This approach keeps computation in optimized native code and avoids custom point-level processing in Python.

### 4.3.5 Flat 2D Tiling and COPC Conversion

The system uses a flat 2D tiling strategy instead of a recursive octree. The tiling workflow is executed as a background task and follows these steps:

1. Download the raw file to a temporary workspace.
2. Read metadata and compute the dataset bounding box.
3. Split the dataset into grid tiles using PDAL.
4. Convert each tile into COPC format.
5. Upload tiles to MinIO and store metadata in MongoDB.
6. Update the dataset status to completed.

The tile size can be set explicitly or computed dynamically based on dataset extent. This keeps the number of tiles reasonable across small and large datasets.

### 4.3.6 Spatial Zone Extraction Workflow

Spatial extraction is driven by a rectangle selection in WGS84. The backend performs the following operations:
- Identify completed datasets overlapping the selected area.
- Reproject the selection into each dataset native coordinate system.
- Query only the tiles that intersect the selection.
- Crop and merge those tiles into a single LAZ file.
- Stream the result back to the client.

This method avoids downloading full datasets and reduces both processing time and network I/O for small selections.

### 4.3.7 Authentication and Role-Based Access

Authentication is implemented with JWT tokens and two roles: admin and user. Admins can upload and process datasets, while regular users can list datasets and request zone extraction. This ensures that heavy processing endpoints are protected without restricting read access.

### 4.3.8 Core API Endpoints

The main endpoints implemented in the backend are:
- POST /auth/login
- GET /health
- POST /lidar/upload
- POST /lidar/process/{dataset_id}
- GET /lidar/datasets
- GET /lidar/datasets/{dataset_id}
- GET /lidar/datasets/{dataset_id}/tiles
- GET /lidar/datasets/{dataset_id}/info
- POST /lidar/tiles/extract-zone

These endpoints cover the full lifecycle from ingestion to retrieval.

## 4.4 Results and Validation

The implementation currently focuses on functional correctness and usability. A formal performance benchmark is planned and follows the benchmarking protocol defined in the project documentation.

### 4.4.1 Performance Metrics

The following metrics are tracked or planned for measurement:

| Metric | Observed Value | Target | Status |
|--------|----------------|--------|--------|
| File processing time (1 GB LAZ) | TBD | < 30 min | Pending |
| Zone extraction latency (small AOI) | TBD | < 60 s | Pending |
| Peak RAM during tiling | TBD | < 4 GB | Pending |
| Point preservation after tiling | Functional check passed | 100 percent | Pass |

### 4.4.2 Qualitative Results

Functional validation confirms that:
- Uploads are stored in MinIO and registered in MongoDB.
- PDAL extracts correct bounds and point counts.
- COPC tiles are generated and indexed correctly.
- The frontend displays dataset footprints and supports area selection.
- Extraction produces a valid LAZ file for the selected area.

### 4.4.3 Comparison with Baselines

The system uses tiled extraction instead of monolithic cropping. The baseline comparison is defined as:

| Approach | Expected Behavior | Status |
|----------|-------------------|--------|
| Tiled extraction | Downloads only overlapping tiles | Implemented |
| Monolithic extraction | Downloads full dataset before crop | Baseline only |

Formal timing comparisons will be completed once benchmark datasets are finalized.

### 4.4.4 Conclusion on Performance

The implementation is stable and complete at the MVP level. Quantitative metrics are pending, but the architecture is aligned with the performance goals and the system already demonstrates end-to-end functionality.

## 4.5 Testing and Validation

### 4.5.1 Unit Testing

Automated tests focus on authentication and access control. The existing tests confirm that:
- Requests without tokens are rejected.
- Regular users cannot access admin-only routes.
- Admin users can access upload endpoints.

### 4.5.2 Integration Testing

Integration testing is performed using Docker Compose and REST clients:
1. Start all services.
2. Upload a LAS or LAZ file.
3. Trigger tiling and wait for completion.
4. Verify tiles are created in object storage.
5. Run a zone extraction request and download the result.

### 4.5.3 User Acceptance Testing

User acceptance testing focuses on usability and workflow clarity. The evaluation includes:
- Upload speed and feedback quality.
- Clarity of dataset status updates.
- Ease of selecting an AOI on the map.
- Correctness of the extracted file.

## 4.6 User Interface and Screenshots

The frontend is a single-page interface designed for quick dataset selection and spatial extraction. The following figures should be included in the final report:

### 4.6.1 Main Dashboard

Figure 4.1: Sidebar with dataset list, roles, and upload controls.

Key features:
- Role-based upload control
- Dataset list with status badges
- Background upload progress

### 4.6.2 Upload and Processing

Figure 4.2: Upload workflow with progress indicator and processing status.

Key features:
- Single-file LAS or LAZ upload
- Immediate processing trigger
- Status refresh every few seconds

### 4.6.3 Map Selection and Extraction

Figure 4.3: Map with dataset footprints and rectangle selection tool.

Key features:
- Dataset footprint polygon or bounding box
- Rectangle selection with coordinate display
- Download action bar

## 4.7 Project Timeline

The project followed an incremental schedule with overlapping development and testing phases.

| Phase | Start | End | Duration | Status |
|-------|-------|-----|----------|--------|
| Requirements | W1 | W2 | 2 weeks | Done |
| Design | W2 | W4 | 2 weeks | Done |
| Implementation | W5 | W10 | 6 weeks | MVP Complete |
| Testing | W11 | W12 | 2 weeks | In Progress |
| Documentation | W13 | W14 | 2 weeks | In Progress |

## 4.8 Chapter Conclusion

This chapter documented the full implementation of the LiDAR Data Manager. The backend integrates FastAPI, MinIO, MongoDB, and PDAL to support ingestion, tiling, and spatial extraction. The flat 2D tiling strategy with COPC conversion provides efficient retrieval for interactive workflows. The frontend delivers a clear user interface for dataset management and map-based selection. The system is functionally complete and ready for formal benchmarking and future extensions.
