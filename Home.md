1] declare the API that is used to read the file:

     Public Declare Auto Function GetPrivateProfileString Lib "Kernel32" (ByVal IpApplicationName As String,
      ByVal IpKeyName As String, ByVal IpDefault As String, ByVal IPReturnedString As 
     System.Text.StringBuilder, ByVal nsize As Integer, ByVal IpFileName As String) As Integer


2] Create a public function that can read anything from any INI file simply by passing a couple of parameters:

     Public Function ReadValue(ByVal section As String, ByVal key As String, ByVal iniPATH As String) As
     String
        Dim sb As New System.Text.StringBuilder(255)

        Dim i = GetPrivateProfileString(section, key, "", sb, 255, iniPATH)
        Return sb.ToString()
      End Function

3] Call the ReadValue function where you need to in order get the data from the INI file:

     ReadValue("GREATPLAINSFILE", "filename", iniFILENAME)

Here is what a sample INI file would look like:

     [GREATPLAINSFILE]
     filename=2015611-9725.csv