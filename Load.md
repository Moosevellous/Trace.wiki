# Add Sheet

If you're starting a new calculation, this is where to start. This button loads one of the blank calculation sheets. The user can then make full use of the available buttons on the ribbon to build the calculation

![AddSheet.JPG](https://github.com/Moosevellous/Trace/blob/master/img/AddSheet.JPG)

# Clone Sheet

Inserts a new sheet of the same type as the current sheet.

# Calc/Field Sheets

Loads one of the pre-built calculation sheets, grouped into:

- Calculation sheets 
- Field sheets
- Equipment Import sheets

![LoadImportSheets.JPG](https://github.com/Moosevellous/Trace/blob/master/img/LoadImportSheets.JPG)

## Standard Calc

Calculations set up for routine work, with users only required to change the inputs to the calculation. The list of Standard Calc sheets is generated from all the files in:

_...TraceRootFolder\Standard Calc Sheets_

Some Standard Calc sheets include:


| CODE | Name                               | Description                                                                                                                       |
|------|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| BA   | Barrier Attenuation                | Implements Maekawa's formula to   predict barrier insertion loss                                                                  |
| CT   | Cross Talk                         | Calculates cross talk paths between   rooms                                                                                       |
| FBI  | Façade Break In                    | Calculates internal noise level   from external source - multiple paths                                                           |
| GLZ  | Noise Ingress Glazing              | Predicts internal noise level of   external noise source through glazing in one-third octave bands                                |
| N1L  | SEPP N-1 Limits                    | Determines Noise Limits under State   Environment Protection Policy No N-1 - Control of Noise from commerce,   industry and trade |
| NR1L | NIRV Limits                        | Determines Recommended Maximum   Noise Levels (RMNLs) under EPA Publication 1411 - Noise in Regional Victoria                     |
| P2W  | SWL to SPL Conversion              | Converts SPL to SWL for up to four   sources. Converts SWL to SPL based on RT of room                                             |
| R2R  | Room to Room Transmission          | Predicts noise levels in a room,   transmitted through a partition from another room                                              |
| RN   | Rain Noise                         | Predicts rain noise based on   roofing system.                                                                                    |
| RT   | RT Calculation                     | Estimates Reverberation Time using   3 methods based on room geometry and finishes.                                               |
| SIA  | Sound Insulation - Airborne        | Calculates Dw and DnTw for measured   wall/floor systems                                                                          |
| SII  | Sound Insulation - Impact          | Calculates LnTw for floor/ceiling   systems                                                                                       |
| SSI  | Simple Spring Isolation Calculator | Checks transmissibility of springs   - no damping                                                                                 |
| JIS  | SPL to SWL (JIS method)            | Converts FCU SPLs to   SWL reverse engineered paths and some assumptions (ROUGH)                                                  |

## Field Sheet

Used to enter information about measurements in the field. Field sheet templates may include:

- Environmental noise measurements
- Airborne Sound Insulation Testing
- Structure-borne Sound Insulation Testing
- Noise Logging

The list of Field sheets is generated from all the files in:

_...TraceRootFolder\Field Sheets_

## Equipment Import

Used to process data from different pieces of equipment. Data can then be further processed for assessment or presented graphically in tables or figures. The list of Equipment Import sheets is generated from all the files in:

_...TraceRootFolder\Equipment Import Sheets_