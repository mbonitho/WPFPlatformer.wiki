Public Module Sprite

    Public Class MovingRectangle
        Public Property Rectangle As Rectangle
        Public Property DirectionRight As Boolean
    End Class

End Module

Module Constants
    Public Const WindowsHeight = 325
    Public Const WindowsWidth = 512
    Public Const Gravity = 4

    Public Const HorizontalSpeedRunning = 24
    Public Const HorizontalSpeedWalking = 8
    Public Const HorinzontalEnemySpeed = 2

    Public Const MaxNbBullets = 5
    Public Const BulletSpeed = 14
    Public Const IntervalShootingMs = 200

    Public Const MaxLife = 3

    Public Const EnemyHeight = 20
    Public Const EnemyWidth = 15
    Public Const FloorHeight = 15
End Module

Public Class Level
    Public Property EnemyList As List(Of MovingRectangle)
    Public Property FloorList As List(Of Rectangle)
End Class

Module Levels
    Private _listLevels As List(Of Level)

    Public Property LevelsList As List(Of Level)
        Get
            If _listLevels Is Nothing Then
                _listLevels = New List(Of Level) From { _
                    New Level() With { _
                        .EnemyList = New List(Of MovingRectangle) From { _
                            New MovingRectangle With { _
                                .Rectangle = New Rectangle With { _
                                            .Margin = New Thickness With {.Top = 290, .Left = 220},
                                            .HorizontalAlignment = HorizontalAlignment.Left,
                                            .VerticalAlignment = VerticalAlignment.Top,
                                            .Fill = New SolidColorBrush(System.Windows.Media.Colors.DarkCyan),
                                            .Width = EnemyWidth,
                                            .Height = EnemyHeight
                                        },
                                .DirectionRight = True},
                            New MovingRectangle With { _
                                .Rectangle = New Rectangle With { _
                                            .Margin = New Thickness With {.Top = 290, .Left = 420},
                                            .HorizontalAlignment = HorizontalAlignment.Left,
                                            .VerticalAlignment = VerticalAlignment.Top,
                                            .Fill = New SolidColorBrush(System.Windows.Media.Colors.DarkCyan),
                                            .Width = EnemyWidth,
                                            .Height = EnemyHeight},
                                .DirectionRight = True},
                            New MovingRectangle With { _
                                .Rectangle = New Rectangle With { _
                                            .Margin = New Thickness With {.Top = 230, .Left = 250},
                                            .HorizontalAlignment = HorizontalAlignment.Left,
                                            .VerticalAlignment = VerticalAlignment.Top,
                                            .Fill = New SolidColorBrush(System.Windows.Media.Colors.DarkCyan),
                                            .Width = EnemyWidth,
                                            .Height = EnemyHeight},
                                .DirectionRight = True}},
                        .FloorList = New List(Of Rectangle) From { _
                            New Rectangle With { _
                                .Margin = New Thickness With {.Top = 310, .Left = 0},
                                .HorizontalAlignment = HorizontalAlignment.Left,
                                .VerticalAlignment = VerticalAlignment.Top,
                                .Fill = New SolidColorBrush(System.Windows.Media.Colors.Firebrick),
                                .Width = WindowsWidth,
                                .Height = FloorHeight
                                },
                            New Rectangle With { _
                                .Margin = New Thickness With {.Top = 250, .Left = 200},
                                .HorizontalAlignment = HorizontalAlignment.Left,
                                .VerticalAlignment = VerticalAlignment.Top,
                                .Fill = New SolidColorBrush(System.Windows.Media.Colors.Bisque),
                                .Width = 100,
                                .Height = FloorHeight
                        }}},
                     New Level() With { _
                        .EnemyList = New List(Of MovingRectangle) From { _
                            New MovingRectangle With { _
                                .Rectangle = New Rectangle With { _
                                            .Margin = New Thickness With {.Top = 290, .Left = 220},
                                            .HorizontalAlignment = HorizontalAlignment.Left,
                                            .VerticalAlignment = VerticalAlignment.Top,
                                            .Fill = New SolidColorBrush(System.Windows.Media.Colors.DarkCyan),
                                            .Width = EnemyWidth,
                                            .Height = EnemyHeight
                                        },
                                .DirectionRight = True},
                            New MovingRectangle With { _
                                .Rectangle = New Rectangle With { _
                                            .Margin = New Thickness With {.Top = 290, .Left = 420},
                                            .HorizontalAlignment = HorizontalAlignment.Left,
                                            .VerticalAlignment = VerticalAlignment.Top,
                                            .Fill = New SolidColorBrush(System.Windows.Media.Colors.DarkCyan),
                                            .Width = EnemyWidth,
                                            .Height = EnemyHeight},
                                .DirectionRight = True},
                            New MovingRectangle With { _
                                .Rectangle = New Rectangle With { _
                                            .Margin = New Thickness With {.Top = 230, .Left = 250},
                                            .HorizontalAlignment = HorizontalAlignment.Left,
                                            .VerticalAlignment = VerticalAlignment.Top,
                                            .Fill = New SolidColorBrush(System.Windows.Media.Colors.DarkCyan),
                                            .Width = EnemyWidth,
                                            .Height = EnemyHeight},
                                .DirectionRight = True}},
                        .FloorList = New List(Of Rectangle) From { _
                            New Rectangle With { _
                                .Margin = New Thickness With {.Top = 310, .Left = 0},
                                .HorizontalAlignment = HorizontalAlignment.Left,
                                .VerticalAlignment = VerticalAlignment.Top,
                                .Fill = New SolidColorBrush(System.Windows.Media.Colors.Firebrick),
                                .Width = WindowsWidth,
                                .Height = FloorHeight
                                },
                            New Rectangle With { _
                                .Margin = New Thickness With {.Top = 250, .Left = 200},
                                .HorizontalAlignment = HorizontalAlignment.Left,
                                .VerticalAlignment = VerticalAlignment.Top,
                                .Fill = New SolidColorBrush(System.Windows.Media.Colors.Bisque),
                                .Width = 100,
                                .Height = FloorHeight
                        }}}}

            End If

            Return _listLevels
        End Get
        Set(value As List(Of Level))
            _listLevels = value
        End Set
    End Property

End Module

Module Input

    Private _allPossibleKeys As List(Of Key)

    Public Function KeysPressed() As List(Of Key)
        Dim r As New List(Of Key)

        If _allPossibleKeys Is Nothing Then
            _allPossibleKeys = [Enum].GetValues((New Key).GetType()).AsQueryable().Cast(Of Key)().ToList()
        End If

        For Each key As Key In _allPossibleKeys
            If (key <> key.None) Then
                If (Keyboard.IsKeyDown(key)) Then
                    r.Add(key)
                End If
            End If
        Next
        Return r
    End Function

End Module

Public Module Collision
    Public Function Collide(rect1 As Rectangle, rect2 As Rectangle) As Boolean

        Return rect1.Margin.Left < rect2.Margin.Left + rect2.Width AndAlso _
                rect1.Margin.Left + rect1.Width > rect2.Margin.Left AndAlso _
                rect1.Margin.Top < rect2.Margin.Top + rect2.Height AndAlso _
                rect1.Height + rect1.Margin.Top > rect2.Margin.Top

        'coté gauche de r1 plus à gauche que coté droit de r2 ET
        'coté droit de r1 plus à droite que coté gauche de r2 ET
        'coté haut de r1 plus haut que coté bas de r2 ET
        'coté bas de r1 plus bas que coté haut de r2
    End Function

    Public Function CollideFromTop(rect1 As Rectangle, rect2 As Rectangle) As Boolean

        Return rect1.Height + rect1.Margin.Top > rect2.Margin.Top AndAlso _
                rect1.Margin.Left < rect2.Margin.Left + rect2.Width AndAlso _
                rect1.Margin.Left + rect1.Width > rect2.Margin.Left AndAlso _
                rect1.Margin.Top < rect2.Margin.Top

        'coté bas de r1 plus bas que coté haut de r2 ET
        '(coté gauche de r1 plus à gauche que coté droit de r2 ET
        'coté droit de r1 plus à droite que coté gauche de r2) ET
        'coté haut de r1 plus haut que coté haut de r2
    End Function

    Public Function CollideFromBottom(rect1 As Rectangle, rect2 As Rectangle) As Boolean

        Return rect1.Margin.Top < rect2.Margin.Top + rect2.Height AndAlso _
                rect1.Margin.Left < rect2.Margin.Left + rect2.Width AndAlso _
                rect1.Margin.Left + rect1.Width > rect2.Margin.Left AndAlso _
                rect1.Margin.Top + rect1.Height > rect2.Margin.Top + rect2.Height

        'coté haut de r1 plus haut que coté bas de r2 ET
        '(coté gauche de r1 plus à gauche que coté droit de r2 ET
        'coté droit de r1 plus à droite que coté gauche de r2) ET
        'coté bas de r1 plus bas que coté bas de r2
    End Function

    Public Function CollideFromLeft(rect1 As Rectangle, rect2 As Rectangle) As Boolean

        Return _
                rect1.Margin.Left + rect1.Width > rect2.Margin.Left AndAlso _
                rect1.Margin.Top < rect2.Margin.Top + rect2.Height AndAlso _
                rect1.Height + rect1.Margin.Top > rect2.Margin.Top AndAlso _
                rect1.Margin.Left < rect2.Margin.Left AndAlso _
                Not (rect1.Margin.Top + rect1.Height > rect2.Margin.Top + rect2.Height AndAlso rect1.Margin.Top < rect2.Margin.Top + rect2.Height) AndAlso _
                Not (rect1.Height + rect1.Margin.Top > rect2.Margin.Top AndAlso rect1.Margin.Top < rect2.Margin.Top)

        'coté droit de r1 plus à droite que coté gauche de r2 ET
        '(coté haut de r1 plus haut que coté bas de r2 ET
        'coté bas de r1 plus bas que coté haut de r2) ET
        'cote gauche de r1 plus a gauche que coté gauche de r2
    End Function

    Public Function CollideFromRight(rect1 As Rectangle, rect2 As Rectangle) As Boolean

        Return rect1.Margin.Left < rect2.Margin.Left + rect2.Width AndAlso _
                rect1.Margin.Top < rect2.Margin.Top + rect2.Height AndAlso _
                rect1.Height + rect1.Margin.Top > rect2.Margin.Top AndAlso _
                rect1.Width + rect1.Margin.Left > rect2.Margin.Left + rect2.Width AndAlso _
                Not (rect1.Margin.Top + rect1.Height > rect2.Margin.Top + rect2.Height AndAlso rect1.Margin.Top < rect2.Margin.Top + rect2.Height) AndAlso _
                Not (rect1.Height + rect1.Margin.Top > rect2.Margin.Top AndAlso rect1.Margin.Top < rect2.Margin.Top)

        'coté gauche de r1 plus à gauche que coté droit de r2 ET
        'coté haut de r1 plus haut que coté bas de r2 ET
        'coté bas de r1 plus bas que coté haut de r2 ET
        'cote droit de r1 plus a droite que coté droit de r2
    End Function
End Module

Imports System.Threading
Imports System.Windows.Threading
Imports System.Text

Class MainWindow

    Private rng As Random

    Private Const debugMode = False

    Private myTimer As DispatcherTimer

    Private currentLevelIndex As Integer

    Private horizontalForce As Integer
    Private verticalForce As Integer
    Private heroGrounded As Boolean
    Private horizontalSpeed As Integer = 2

    Private facingRight As Boolean
    Private lastTimeShot As DateTime
    Private lastTimeHit As DateTime

    Private currentLife As Byte
    Private levelFinished As Boolean

    Private FloorList As List(Of Rectangle)
    Private BulletList As List(Of MovingRectangle)
    Private EnemyList As List(Of MovingRectangle)

    Private lblDebug As Label

    Private Property heroX
        Get
            Return heroRect.Margin.Left
        End Get
        Set(value)
            heroRect.Margin = New Thickness With {.Left = value,
                                                  .Top = heroRect.Margin.Top,
                                                  .Right = heroRect.Margin.Right,
                                                  .Bottom = heroRect.Margin.Bottom}
        End Set
    End Property

    Private Property heroY
        Get
            Return heroRect.Margin.Top
        End Get
        Set(value)
            heroRect.Margin = New Thickness With {.Left = heroRect.Margin.Left,
                                                  .Top = value,
                                                  .Right = heroRect.Margin.Right,
                                                  .Bottom = heroRect.Margin.Bottom}
        End Set
    End Property

    Private ReadOnly Property heroBottom
        Get
            Return heroRect.Margin.Top + heroRect.Height
        End Get
    End Property

    Private ReadOnly Property heroRight
        Get
            Return heroRect.Margin.Left + heroRect.Width
        End Get
    End Property

    Public Sub New()
        InitializeComponent()

        verticalForce = 0

        'rng = New Random(CInt(DateTime.Now.Ticks))

        facingRight = True
        levelFinished = False


        currentLife = MaxLife
        lastTimeHit = DateTime.Now

        'initialize floor
        FloorList = New List(Of Rectangle)

        'initialize enemies
        EnemyList = New List(Of MovingRectangle)

        'bullets
        BulletList = New List(Of MovingRectangle)
        lastTimeShot = DateTime.Now

        'load level
        currentLevelIndex = 0
        LoadLevel(LevelsList(currentLevelIndex))

        'timer
        myTimer = New DispatcherTimer()
        AddHandler myTimer.Tick, AddressOf MainLoop
        myTimer.Start()

        'debug label
        If debugMode Then
            lblDebug = New Label With {.HorizontalAlignment = Windows.HorizontalAlignment.Right, .VerticalAlignment = Windows.VerticalAlignment.Bottom}
            MainGrid.Children.Add(lblDebug)
            AddHandler myTimer.Tick, AddressOf UpdateDebugLabel
        End If

    End Sub

    Private Sub LoadLevel(lvl As Level)

        levelFinished = False

        For Each enm As MovingRectangle In EnemyList
            MainGrid.Children.Remove(enm.Rectangle)
        Next
        EnemyList.Clear()

        For Each fl As Rectangle In FloorList
            MainGrid.Children.Remove(fl)
        Next
        FloorList.Clear()

        MoveRectTo(heroRect, 20, 20)

        For Each fl As Rectangle In lvl.FloorList
            AddFloor(fl.Margin.Left, fl.Margin.Top, fl.Width, fl.Height, fl.Fill)
        Next

        For Each enm As MovingRectangle In lvl.EnemyList
            AddEnemy(enm.Rectangle.Margin.Left, enm.Rectangle.Margin.Top, enm.Rectangle.Width, enm.Rectangle.Height, enm.DirectionRight, enm.Rectangle.Fill)
        Next

        lblCurrLv.Content = String.Format("Level {0}", currentLevelIndex + 1)
    End Sub

    Private Sub AddBullet()
        If BulletList.Count > MaxNbBullets - 1 Then
            Exit Sub
        End If

        If lastTimeShot.AddMilliseconds(IntervalShootingMs) > DateTime.Now Then
            Exit Sub
        End If

        lastTimeShot = DateTime.Now

        Dim rect As New Rectangle With {
            .Margin = New Thickness With {.Top = CInt(heroRect.Margin.Top + (heroRect.Height / 2)), .Left = heroRight},
            .Height = 5,
            .Width = 5,
            .HorizontalAlignment = Windows.HorizontalAlignment.Left,
            .VerticalAlignment = Windows.VerticalAlignment.Top,
            .Fill = New SolidColorBrush(System.Windows.Media.Colors.Black)}

        Dim bullet As New MovingRectangle With {.DirectionRight = facingRight, .Rectangle = rect}

        BulletList.Add(bullet)
        MainGrid.Children.Add(rect)
    End Sub

    Private Sub AddEnemy(x As Integer, y As Integer, width As Integer, height As Integer, directionRight As Boolean, brush As SolidColorBrush)

        Dim enemyRect As New Rectangle With {
            .Name = "Enemy" & EnemyList.Count,
            .Margin = New Thickness With {.Top = y, .Left = x},
            .Height = height,
            .Width = width,
            .HorizontalAlignment = Windows.HorizontalAlignment.Left,
            .VerticalAlignment = Windows.VerticalAlignment.Top,
            .Fill = brush}

        Dim enemy As New MovingRectangle With {
            .Rectangle = enemyRect,
            .DirectionRight = directionRight
            }

        EnemyList.Add(enemy)
        MainGrid.Children.Add(enemyRect)
    End Sub

    Private Sub AddFloor(x As Integer, y As Integer, width As Integer, height As Integer, brush As SolidColorBrush)

        Dim floor As New Rectangle With {
            .Margin = New Thickness With {.Top = y, .Left = x},
            .Height = height,
            .Width = width,
            .HorizontalAlignment = Windows.HorizontalAlignment.Left,
            .VerticalAlignment = Windows.VerticalAlignment.Top,
            .Fill = brush}

        FloorList.Add(floor)
        MainGrid.Children.Add(floor)
    End Sub

    Private Sub MainLoop(sender As Object, e As EventArgs)

        '''''''''''''''''
        'read input
        '''''''''''''''''
        ReadInput()

        '''''''''''''''''
        'check if hero grounded
        '''''''''''''''''
        heroGrounded = False

        For Each floor As Rectangle In FloorList
            If CollideFromTop(heroRect, floor) _
                AndAlso Not CollideFromLeft(heroRect, floor) _
                AndAlso Not CollideFromRight(heroRect, floor) Then
                heroGrounded = True
            End If
            Exit For
        Next

        Dim newHeroX As Integer = heroX
        Dim newHeroY As Integer = heroY

        '''''''''''''''''
        'move up or down
        '''''''''''''''''
        If verticalForce > 0 Then
            'is jumping, no gravity
            verticalForce = Math.Max(0, verticalForce - Gravity)
            newHeroY = Math.Max(heroY - horizontalSpeed, 0) 'formerly - gravity

            'Dim tmpRect As New Rectangle() With {.Margin = New Thickness With {.Top = newHeroY, .Left = heroRect.Margin.Left}}

            For Each floor As Rectangle In FloorList
                If CollideFromBottom(heroRect, floor) Then
                    newHeroY = floor.Margin.Top + floor.Height
                    verticalForce = 0
                    Exit For
                End If
            Next
        Else
            'gravity, but only if not grounded
            If Not heroGrounded Then
                newHeroY = Math.Min(heroY + horizontalSpeed, WindowsHeight - heroRect.Height) 'formerly + gravity

                For Each floor As Rectangle In FloorList
                    If CollideFromTop(heroRect, floor) Then
                        newHeroY = floor.Margin.Top - heroRect.Height + 1
                        verticalForce = 0
                        heroGrounded = True
                        Exit For
                    End If
                Next
            End If
        End If

        '''''''''''''''''
        'move left or right
        '''''''''''''''''
        If horizontalForce > 0 Then 'Move right
            facingRight = True
            horizontalForce = Math.Max(horizontalForce - horizontalSpeed, 0)
            newHeroX = Math.Min(newHeroX + horizontalSpeed, WindowsWidth - heroRect.Width)

            For Each floor As Rectangle In FloorList
                If CollideFromLeft(heroRect, floor) Then
                    newHeroX = floor.Margin.Left - heroRect.Width
                    Exit For
                End If
            Next
        ElseIf horizontalForce < 0 Then 'Move left
            facingRight = False
            horizontalForce = Math.Min(horizontalForce + horizontalSpeed, 0)
            newHeroX = Math.Max(newHeroX - horizontalSpeed, 0)

            For Each floor As Rectangle In FloorList
                If CollideFromRight(heroRect, floor) Then
                    newHeroX = floor.Margin.Left + floor.Width
                    Exit For
                End If
            Next
        End If

        '''''''''''''''''
        'collision with enemy
        '''''''''''''''''
        For Each enemy As MovingRectangle In EnemyList
            If Collide(heroRect, enemy.Rectangle) AndAlso lastTimeHit.AddSeconds(1) < DateTime.Now Then
                currentLife = Math.Max(currentLife - 1, 0)
                lastTimeHit = DateTime.Now
            End If
        Next

        '''''''''''''''''
        'move bullets
        '''''''''''''''''
        Dim bulletListCopy = BulletList.ToArray()
        Dim enemyArray = EnemyList.ToArray()

        For Each bullet As MovingRectangle In bulletListCopy
            'move
            Dim spd = If(bullet.DirectionRight, BulletSpeed, BulletSpeed * -1)
            MoveRectRelativeTo(bullet.Rectangle, spd, 0)

            'check collision with enemy
            For Each enemy As MovingRectangle In enemyArray
                If Collide(bullet.Rectangle, enemy.Rectangle) Then

                    EnemyList.Remove(enemy)
                    MainGrid.Children.Remove(enemy.Rectangle)
                    enemy = Nothing

                    BulletList.Remove(bullet)
                    MainGrid.Children.Remove(bullet.Rectangle)
                    bullet = Nothing
                    Exit For
                End If
            Next
        Next

        '''''''''''''''''
        'remove bullets
        '''''''''''''''''
        Dim bulletsToRemove = BulletList.Where(Function(x) x.Rectangle.Margin.Left > WindowsWidth + 10 OrElse x.Rectangle.Margin.Left < -10).ToList()
        For Each bullet As MovingRectangle In bulletsToRemove
            BulletList.Remove(bullet)
            MainGrid.Children.Remove(bullet.Rectangle)
            bullet = Nothing
        Next

        '''''''''''''''''
        'move enemies
        '''''''''''''''''
        For Each enm As MovingRectangle In EnemyList
            Dim speed As Integer = If(enm.DirectionRight, HorinzontalEnemySpeed, HorinzontalEnemySpeed * -1)
            Dim newEnemyX As Integer = enm.Rectangle.Margin.Left + speed

            'stay within boundaries
            If newEnemyX < 0 Then
                newEnemyX = 0
                enm.DirectionRight = Not enm.DirectionRight
            End If
            If newEnemyX > WindowsWidth Then
                newEnemyX = WindowsWidth
                enm.DirectionRight = Not enm.DirectionRight
            End If

            'turn back if touches edge of the platform
            Dim floor As Rectangle = FloorList.FirstOrDefault(Function(x) CollideFromTop(x, enm.Rectangle))

            If newEnemyX < floor.Margin.Left Then
                newEnemyX = floor.Margin.Left
                enm.DirectionRight = Not enm.DirectionRight
            End If
            If newEnemyX > floor.Margin.Left + floor.Width Then
                newEnemyX = floor.Margin.Left + floor.Width
                enm.DirectionRight = Not enm.DirectionRight
            End If


            MoveRectTo(enm.Rectangle, newEnemyX, enm.Rectangle.Margin.Top)
        Next

        '''''''''''''''''
        'display life
        '''''''''''''''''
        If currentLife < 3 Then
            life3.Visibility = Windows.Visibility.Hidden
        End If

        If currentLife < 2 Then
            life2.Visibility = Windows.Visibility.Hidden
        End If

        If currentLife < 1 Then
            life1.Visibility = Windows.Visibility.Hidden
        End If

        ''''''''''''''''
        'Check defeat conditions
        ''''''''''''''''


        ''''''''''''''''
        'Check victory conditions
        ''''''''''''''''
        If Not EnemyList.Any AndAlso Not levelFinished Then
            currentLevelIndex += 1
            levelFinished = True
            If currentLevelIndex < LevelsList.Count Then
                'load next level
                LoadLevel(LevelsList(currentLevelIndex))
            Else
                MsgBox("Congratulations!")
            End If
        End If

        'move hero
        MoveRectTo(heroRect, newHeroX, newHeroY)

        'wait before next frame
        Thread.Sleep(20)
    End Sub

    Private Sub ReadInput()

        Dim kp As List(Of Key) = KeysPressed()

        'jump
        If kp.Contains(Key.Z) Then
            If heroGrounded Then
                'verticalForce = Math.Min(verticalForce + gravity * 7, gravity * 20)
                verticalForce = Gravity * 10
            End If
        End If

        'shoot
        If kp.Contains(Key.A) Then
            AddBullet()
        End If

        'run
        If kp.Contains(Key.X) Then
            horizontalSpeed = HorizontalSpeedRunning
        Else
            horizontalSpeed = HorizontalSpeedWalking
        End If

        'move left or right
        If kp.Contains(Key.Right) Then
            horizontalForce = horizontalSpeed * 2
        ElseIf kp.Contains(Key.Left) Then
            horizontalForce = -horizontalSpeed * 2
        End If

        'reset
        If kp.Contains(Key.R) Then
            currentLevelIndex = 0
            LoadLevel(LevelsList(currentLevelIndex))
        End If
    End Sub

    Public Sub MoveRectTo(rect As Rectangle, x As Integer, y As Integer)
        rect.Margin = New Thickness With {.Left = x, .Top = y, .Right = rect.Margin.Right, .Bottom = rect.Margin.Bottom}
    End Sub

    Public Sub MoveRectRelativeTo(rect As Rectangle, x As Integer, y As Integer)
        rect.Margin = New Thickness With {.Left = rect.Margin.Left + x, .Top = rect.Margin.Top + y, .Right = rect.Margin.Right, .Bottom = rect.Margin.Bottom}
    End Sub

    Private Sub UpdateDebugLabel(sender As Object, e As EventArgs)
        Dim sb As New StringBuilder

        sb.AppendLine(String.Format("HorizontalForce : {0}", horizontalForce))
        sb.AppendLine(String.Format("VerticalForce : {0}", verticalForce))

        sb.AppendLine(String.Format("heroX : {0}", heroX))
        sb.AppendLine(String.Format("heroY : {0}", heroY))

        sb.AppendLine(String.Format("isGrounded : {0}", heroGrounded))


        lblDebug.Content = sb.ToString
    End Sub

End Class

<Window x:Name="MainWindow1" x:Class="MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="512" ResizeMode="NoResize"
        Background="CornflowerBlue" >
    <Grid x:Name="MainGrid">
        <Rectangle x:Name="heroRect" Fill="Coral" HorizontalAlignment="Left" Height="20" Margin="10,238,0,0" VerticalAlignment="Top" Width="15"/>

        <Rectangle x:Name="life3" Fill="red" HorizontalAlignment="left" Height="20" Margin="96,3,0,0" Stroke="Black" VerticalAlignment="Top" Width="20"/>
        <Rectangle x:Name="life2" Fill="red" HorizontalAlignment="left" Height="20" Margin="71,3,0,0" Stroke="Black" VerticalAlignment="Top" Width="20"/>
        <Rectangle x:Name="life1" Fill="red" HorizontalAlignment="left" Height="20" Margin="46,3,0,0" Stroke="Black" VerticalAlignment="Top" Width="20"/>

        <Label Content="Life" HorizontalAlignment="Left" Margin="-2,-4,0,0" VerticalAlignment="Top" FontFamily="Consolas" FontWeight="ExtraBold" FontSize="18"/>
        <Label x:Name="lblCurrLv" Content="Level 1" HorizontalAlignment="Right" Margin="-2,-4,0,0" VerticalAlignment="Top" FontFamily="Consolas" FontWeight="ExtraBold" FontSize="18"/>
    </Grid>
</Window>
