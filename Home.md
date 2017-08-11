Welcome to the WPFPlatformer wiki!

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


Module Collision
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

    Private Const WindowsHeight = 325
    Private Const WindowsWidth = 768
    Private Const HorizontalSpeedRunning = 5
    Private Const HorizontalSpeedWalking = 2
    Private Const BulletSpeed = 10
    Private Const MaxLife = 3

    Private rng As Random

    Private Const debugMode = True

    Private gravity As Integer
    Private myTimer As DispatcherTimer

    Private horizontalForce As Integer
    Private verticalForce As Integer
    Private heroGrounded As Boolean
    Private horizontalSpeed As Integer = 2

    Private facingRight As Boolean
    Private lastTimeShot As DateTime
    Private lastTimeHit As DateTime

    Private currentLife As Byte

    Private FloorList As List(Of Rectangle)
    Private BulletList As List(Of Bullet)
    Private EnemyList As List(Of Shape)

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

        gravity = 8
        verticalForce = 0

        'rng = New Random(CInt(DateTime.Now.Ticks))

        facingRight = True

        currentLife = MaxLife
        lastTimeHit = DateTime.Now

        'initialize floor
        FloorList = New List(Of Rectangle) From {floor1, floor2, floor3, floor4}

        'initialize enemies
        EnemyList = New List(Of Shape) From {enemy1}

        'bullets
        BulletList = New List(Of Bullet)
        lastTimeShot = DateTime.Now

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

    Private Sub AddBullet()
        If BulletList.Count > 2 Then
            Exit Sub
        End If

        If lastTimeShot.AddSeconds(0.3) > DateTime.Now Then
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

        Dim bullet As New Bullet With {.DirectionRight = facingRight, .Rectangle = rect}

        BulletList.Add(bullet)
        MainGrid.Children.Add(rect)
    End Sub

    Private Sub AddEnemy(x As Integer, y As Integer)

        Dim enemy As New Rectangle With {
            .Margin = New Thickness With {.Top = y, .Left = x},
            .Height = 35,
            .Width = 35,
            .HorizontalAlignment = Windows.HorizontalAlignment.Left,
            .VerticalAlignment = Windows.VerticalAlignment.Top,
            .Fill = New SolidColorBrush(System.Windows.Media.Colors.DarkCyan)}

        EnemyList.Add(enemy)
        MainGrid.Children.Add(enemy)
    End Sub

    Private Sub AddFloor(x As Integer, y As Integer)

        Dim floor As New Rectangle With {
            .Margin = New Thickness With {.Top = y, .Left = x},
            .Height = 35,
            .Width = 35,
            .HorizontalAlignment = Windows.HorizontalAlignment.Left,
            .VerticalAlignment = Windows.VerticalAlignment.Top,
            .Fill = New SolidColorBrush(System.Windows.Media.Colors.Bisque)}

        EnemyList.Add(floor)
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
            verticalForce = Math.Max(0, verticalForce - gravity)
            newHeroY = Math.Max(heroY - gravity, 0)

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
                newHeroY = Math.Min(heroY + gravity, WindowsHeight - heroRect.Height)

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
        For Each enemy As Shape In EnemyList
            If Collide(heroRect, enemy) AndAlso lastTimeHit.AddSeconds(1) < DateTime.Now Then
                currentLife = Math.Max(currentLife - 1, 0)
                lastTimeHit = DateTime.Now
            End If
        Next

        '''''''''''''''''
        'move bullets
        '''''''''''''''''
        For Each bullet As Bullet In BulletList
            Dim spd = If(bullet.DirectionRight, BulletSpeed, BulletSpeed * -1)
            MoveRectRelativeTo(bullet.Rectangle, spd, 0)

            'check collision with enemy
            Dim enemyArray() As Rectangle = New Rectangle(EnemyList.Count - 1) {}
            EnemyList.CopyTo(enemyArray)

            For Each enemy As Rectangle In enemyArray
                If Collide(bullet.Rectangle, enemy) Then
                    EnemyList.Remove(enemy)
                    MainGrid.Children.Remove(enemy)
                End If
            Next

        Next

        '''''''''''''''''
        'remove bullets
        '''''''''''''''''
        Dim bulletsToRemove = BulletList.Where(Function(x) x.Rectangle.Margin.Left > WindowsWidth + 10 OrElse x.Rectangle.Margin.Left < -10).ToList()
        For Each bullet As Bullet In bulletsToRemove
            BulletList.Remove(bullet)
            MainGrid.Children.Remove(bullet.Rectangle)
            bullet = Nothing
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
                verticalForce = gravity * 20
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

