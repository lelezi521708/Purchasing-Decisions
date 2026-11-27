# PriceWatch — Setup and Restore

## Requirements
Docker Desktop with Linux containers (or Docker Engine and Compose), internet access for the initial image download and dependency installation, and available local port 1882.
Extract the ZIP completely before running commands. Run commands from this directory, which contains compose.yaml and Dockerfile.

## First-time setup
Start MongoDB:
    docker compose -p pricewatch-submission up -d comp7503-mongo
Check readiness:
    docker compose -p pricewatch-submission exec -T comp7503-mongo mongosh --quiet --eval 'db.runCommand({ping:1}).ok'
If it is still starting, retry the readiness command. Expected result: 1.
Restore into this project's initially empty database:
    docker compose -p pricewatch-submission exec -T comp7503-mongo mongorestore --archive=/backup/comp7503.archive.gz --gzip
Expected restore result: 867505 documents, 0 failures.
Verify counts:
    docker compose -p pricewatch-submission exec -T comp7503-mongo mongosh comp7503 --quiet --eval 'db.pricewatch_batches.countDocuments({})'
    docker compose -p pricewatch-submission exec -T comp7503-mongo mongosh comp7503 --quiet --eval 'db.pricewatch_history.countDocuments({})'
Expected: 34 and 864729.
Build and start Node-RED:
    docker compose -p pricewatch-submission up -d --build nodered
    docker compose -p pricewatch-submission logs --tail=60 nodered
Wait for "Started flows".

## URLs
Editor: http://localhost:1882
A: http://localhost:1882/dashboard/prices
B: http://localhost:1882/dashboard/categories
C: http://localhost:1882/dashboard/history

## Later starts and stopping
Once restored, restart with:
    docker compose -p pricewatch-submission up -d
Stop with:
    docker compose -p pricewatch-submission stop
Repeat starts preserve MongoDB data in the named volume. Restore is a first-time step: repeating it against populated collections causes duplicate-ID errors.
The image contains runtime files and locked dependencies. To use modified runtime/flows.json, rebuild and recreate Node-RED:
    docker compose -p pricewatch-submission up -d --build --force-recreate nodered

## Dataset
Capture range (Hong Kong): 18 October 2026 15:00:45.978 to 21 November 2026 16:12:35.595.
34 batch records, 864729 history records, 2741 legacy records, 1 connection-test record.
History count includes missing prices and historical records outside the successful-batch query sample. Dashboard analysis uses matching records from successful schema-compatible batches.
Automatic acquisition is paused (no startup trigger or repeat interval). The collection inject can still be triggered manually. This snapshot was exported on 26 November 2026.
Favorites use browser localStorage and are not included in the database backup; different browsers and ports have separate Favorites.

## Demonstration checks
A: search P000005293 and compare listed package quotations.
B: All categories; merchant A PARKNSHOP, B WELLCOME; all subcategories. Common 1392; A lower 477, tied 540, B lower 375.
B: JASONS/WELLCOME across all categories. Common 1619; JASONS lower 11, tied 765, WELLCOME lower 843.
C: Merchant trends; JASONS/WELLCOME; All categories; All dates; Compare.
Correlation: 53048 product–interval pairs, 2245 changing pairs, Pearson r rounded to 0.983.
Sensitivity subset: 52227 pairs, r rounded to 0.940.
The fixed-sample trends table and paired-interval correlation have distinct eligibility rules, explained on the page.

## Submission report
Add the completed report PDF (and optionally DOCX) to report/ before submission. This package intentionally contains no draft report.
Dockerfile builds the application, compose.yaml defines both services, runtime/flows.json is the full flow export. Asset sources are in docs/.
