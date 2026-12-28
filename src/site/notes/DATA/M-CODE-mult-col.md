---
{"dg-publish":true,"permalink":"/data/m-code-mult-col/","tags":["Power_query","Data"],"noteIcon":"","created":"2026-07-10T11:12:56.366-04:00","updated":"2024-07-21T15:17:32.128-04:00","dg-note-properties":{"date_created":"2023-12-03T10:12:00","date_modified":"2024-03-01 19:43","tags":["Power_query","Data"]}}
---

[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

//let
//    Source = #"Families-Parents-Students-LIST",
  //  #"Renamed Columns" = Table.RenameColumns(Source,{{"CHILD GRADE", "GRADE"}})
//in
  //  #"Renamed Columns"

         let

//Read in the data and set data types
    Source = Excel.CurrentWorkbook(){[Name="FAM"]}[Content],
    #"Changed Type" = Table.TransformColumnTypes(Source,{
        {"C_FNAME", type text}, {"C_LNAME", type text}, {"GRADE", type text}, 
        {"FAMILY", type text}, {"EMAIL", type text},{"ADDRESS", type text},{"PHONE", type text },{"DONATION", type text}}),

//Unpivot columns other than the two Parent columns
    #"Unpivoted Other Columns" = Table.UnpivotOtherColumns(#"Changed Type", 
        {"EMAIL", "PHONE", "ADDRESS", "DONATION", "FAMILY"}, "Attribute", "Value"),

//Group by the Parent Columns
//Then add an index colum to each sub-table
    #"Grouped Rows" = Table.Group(#"Unpivoted Other Columns", {"EMAIL", "PHONE", "ADDRESS", "DONATION", "FAMILY"}, {
        {"idx", each  Table.AddIndexColumn(_,"idx"),Int64.Type}}),

//Add integer/divide by 3 column to each subtable to differentiate the different children
//Note that we set the data type to Text for later combining with the Attributes
    #"Added Custom" = Table.AddColumn(#"Grouped Rows", "int/div", 
        each Table.TransformColumnTypes(
            Table.AddColumn([idx], "Integer-Division", 
                each Number.IntegerDivide([idx], 3)),{"Integer-Division",Text.Type})),

//Combine Attribute and int/divide column to create unique names for each child/column
    #"Added Custom1" = Table.AddColumn(#"Added Custom", "childNum", 
        each Table.CombineColumns([#"int/div"],
            {"Attribute","Integer-Division"},
                Combiner.CombineTextByDelimiter("."),"Attribute")),

//Remove unneeded columns
    #"Removed Columns" = Table.RemoveColumns(#"Added Custom1",{"idx", "int/div"}),

//Pivot each sub-table
    #"Added Custom2" = Table.AddColumn(#"Removed Columns", "pivot subtable", each 
        let 
            //Remove columns we don't want when we pivot
            x=Table.RemoveColumns([childNum],{"EMAIL", "PHONE", "ADDRESS", "DONATION", "FAMILY", "idx"})
        in 
            Table.Pivot(x,x[Attribute],"Attribute","Value")),

//Remove unneeded columns and expand the pivot subtables
//May need to generate the list of expanded column names dynamically
    #"Removed Columns1" = Table.RemoveColumns(#"Added Custom2",{"childNum"}),
    #"Expanded pivot subtable" = Table.ExpandTableColumn(#"Removed Columns1", "pivot subtable", 
        {"C_FNAME.0", "C_LNAME.0", "GRADE.0", "C_FNAME.1", "C_LNAME.1", "GRADE.1", "C_FNAME.2", "C_LNAME.2", "GRADE.2", "C_FNAME.3", "C_LNAME.3", "GRADE.3","C_FNAME.4", "C_LNAME.4", "GRADE.4","C_FNAME.5", "C_LNAME.5", "GRADE.5"}, 
        {"C_FNAME.0", "C_LNAME.0", "GRADE.0", "C_FNAME.1", "C_LNAME.1", "GRADE.1", "C_FNAME.2", "C_LNAME.2", "GRADE.2", "C_FNAME.3", "C_LNAME.3", "GRADE.3","C_FNAME.4", "C_LNAME.4", "GRADE.4","C_FNAME.5", "C_LNAME.5", "GRADE.5"})
in
    #"Expanded pivot subtable"



------------

 let

//Read in the data and set data types
    Source = Excel.CurrentWorkbook(){[Name="FAM"]}[Content],
    #"Changed Type" = Table.TransformColumnTypes(Source,{
        {"student_id", Int64.Type}, {"Child_LAST_NAME", type text}, {"Child_FIRST_NAME", type text} {"CHILD_GRADE", type text}, 
        {"Final_Amount", Int64.Type},{"PARTICIPATED",type text}}),

//Unpivot columns other than the two transactions
    #"Unpivoted Other Columns" = Table.UnpivotOtherColumns(#"Changed Type", 
        {"student_id", "LAST_NAME", "CHILD_LAST_NAME", "CHILD_FIRST_NAME", "CHILD_GRADE","PARTICIPATED"}, "Attribute", "Value"),

//Group by the LAST_NAME Columns
//Then add an index colum to each sub-table
    #"Grouped Rows" = Table.Group(#"Unpivoted Other Columns", {"EMAIL", "PHONE", "ADDRESS", "DONATION", "FAMILY"}, {
        {"idx", each  Table.AddIndexColumn(_,"idx"),Int64.Type}}),

//Add integer/divide by 3 column to each subtable to differentiate the different children
//Note that we set the data type to Text for later combining with the Attributes
    #"Added Custom" = Table.AddColumn(#"Grouped Rows", "int/div", 
        each Table.TransformColumnTypes(
            Table.AddColumn([idx], "Integer-Division", 
                each Number.IntegerDivide([idx], 3)),{"Integer-Division",Text.Type})),

//Combine Attribute and int/divide column to create unique names for each child/column
    #"Added Custom1" = Table.AddColumn(#"Added Custom", "childNum", 
        each Table.CombineColumns([#"int/div"],
            {"Attribute","Integer-Division"},
                Combiner.CombineTextByDelimiter("."),"Attribute")),

//Remove unneeded columns
    #"Removed Columns" = Table.RemoveColumns(#"Added Custom1",{"idx", "int/div"}),

//Pivot each sub-table
    #"Added Custom2" = Table.AddColumn(#"Removed Columns", "pivot subtable", each 
        let 
            //Remove columns we don't want when we pivot
            x=Table.RemoveColumns([childNum],{"EMAIL", "PHONE", "ADDRESS", "DONATION", "FAMILY", "idx"})
        in 
            Table.Pivot(x,x[Attribute],"Attribute","Value")),

//Remove unneeded columns and expand the pivot subtables
//May need to generate the list of expanded column names dynamically
    #"Removed Columns1" = Table.RemoveColumns(#"Added Custom2",{"childNum"}),
    #"Expanded pivot subtable" = Table.ExpandTableColumn(#"Removed Columns1", "pivot subtable", 
        {"Child_FNAME.0", "Child_LNAME.0", "GRADE.0", "Child_FNAME.1", "Child_LNAME.1", "GRADE.1", "Child_FNAME.2", "Child_LNAME.2", "GRADE.2"}, 
        {"Child_FNAME.0", "Child_LNAME.0", "GRADE.0", "Child_FNAME.1", "Child_LNAME.1", "GRADE.1", "Child_FNAME.2", "Child_LNAME.2", "GRADE.2"})
in
    #"Expanded pivot subtable"

