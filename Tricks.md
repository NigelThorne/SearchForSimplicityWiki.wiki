# Some hacks for life

## How do you get the filename of the word document or excel workbook you have open?
I used to saveAs the document, then rightclick then look for the file in file dialog, then copy the path... Yuk!

Now... 

Create a module with the following code... then import it into MSWord (in the Normal modules) and Excel. 
Add a reference to the FM20.dll.
Add a shortcut to the related macro... and there you go.

    ' Requires C:\Windows\SysWow64\FM20.dll
    ' or C:\Windows\System32\FM20.dll
    Sub CopyPathToClipboard_Word()
        Dim strPfad As String
        Dim mText As DataObject
        Set mText = New DataObject
    
        strPfad = ActiveDocument.Path & "\" & ActiveDocument.Name
        mText.SetText strPfad
        mText.PutInClipboard
    End Sub

    Sub CopyPathToClipboard_Excel()
        Dim strPfad As String
        Dim mText As DataObject
        Set mText = New DataObject
    
        strPfad = ActiveWorkbook.Path & "\" & ActiveWorkbook.Name
        mText.SetText strPfad
        mText.PutInClipboard
    End Sub
