todo<br/>
    Cette fonction utilise les constructions suivantes :
       . pour déclarer une directive : #<DEFINE %Nom_De_Directive_A%>
       . pour annuler une directive :   #<UNDEF %Nom_De_Directive_A%>.
.
    Chacune de ces directives doit être placée en début de ligne et peut être
    précédées d'un ou plusieurs caractères espaces ou tabulation.
    Le nom de directive ne doit pas contenir d'espace ou de tabulation.
.
    Ces directives peuvent êtres imbriquées:
     #<DEFINE %Nom_De_Directive_A%>

      #<DEFINE %Nom_De_Directive_B%>
      #<UNDEF %Nom_De_Directive_B%>

     #<UNDEF %Nom_De_Directive_A%>
.
    Par principe la construction suivante n'est pas autorisée :
     #<DEFINE %Nom_De_Directive_A%>

      #<DEFINE %Nom_De_Directive_B%>
      #<UNDEF %Nom_De_Directive_A%>  #fin de directive erronée

     #<UNDEF %Nom_De_Directive_B%>
.
    Ni celle-ci :
     #<DEFINE %Nom_De_Directive_A%>

      #<UNDEF %Nom_De_Directive_B%>
      #<DEFINE %Nom_De_Directive_B%>

     #<UNDEF %Nom_De_Directive_A%>
.
    La présence de directives DEFINE ou UNDEF orpheline génére une erreur.
<br/>
---- 
<br/>
 $Code=@'
      Function Test-Directive {
        Write-Host "Test"
       #<DEFINE %DEBUG%>
        Write-Debug "$DebugPreference"
       #<UNDEF %DEBUG%>
      }
    '@ > C:\Temp\Test1.PS1

    Get-Content C:\Temp\Test1.PS1 -ReadCount 0|
     Edit-Template -Clean
.
    Description
    -----------
    La première instruction crée un fichier contenant du code, dans lequel on
    déclare une directive DEBUG. La seconde instruction lit le fichier en
    une seule étape, car on indique à l'aide du paramétre -ReadCount de
    récupèrer un tableau de chaînes. Le paramétre Clean filtrera toutes les
    lignes contenant une directive, ainsi configuré le code transformé
    correspondra à ceci :

      Function Test-Directive {
        Write-Host "Test"
        Write-Debug "$ErrorActionPreference"
      }

