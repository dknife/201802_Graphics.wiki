``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import math

angle = 0
fovy = 45


def drawBintang(r, x, y) :
    glBegin(GL_POLYGON)
    degree = 0
    for i in range(0, 10):
        degree = i * 360.0 / 10;
        rad = 3.141592 * degree / 180.
        s = 1
        if i % 2 == 0 : # 짝수
            s = 0.5
        glVertex2f(s*r * math.cos(rad) + x, s*r * math.sin(rad) + y)
    glEnd()

def drawNgon(n, r, x, y) :
    glBegin(GL_POLYGON)
    degree = 0
    for i in range(0, n):
        degree = i * 360.0 / n;
        rad = 3.141592 * degree / 180.
        glVertex2f(r * math.cos(rad) + x, r * math.sin(rad) + y)
    glEnd()

def myKeyboard(key, x, y) :
    global fovy

    if key == b'x' :
        exit(1)
    elif key == b',' :
        fovy += 3
    elif key == b'.' :
        fovy -= 3



def myDisplay() :
    global angle, fovy

    glMatrixMode(GL_PROJECTION)
    # SET PROJECTION MATRIX WITH IDENTITY
    glLoadIdentity()
    gluPerspective(fovy, 1.0, 0.1, 100.0)


    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0, 0, 2, 0, 0, 0, 0, 1, 0)

    glRotatef(angle, 0,1,0)


    # camera move
    # gluLookAt(eyex, eyey, eyez, tarx, tary, tarz, upx, upy, upz)


    angle += 0.1


    glClear(GL_COLOR_BUFFER_BIT)


    # 별 그리기!
    glColor3f(1, 1, 0)
    drawBintang(0.25, -0.5, 0.75)
    drawBintang(0.125,  0.5, 0.75)
    drawBintang(0.15, -0.25, 0.75)
    # 원그리기 혹은 n각형 그리기!!!!

    drawNgon(20, 0.125, 0.5, 0.5)


    glBegin(GL_QUADS)
    glColor3f(0, 0, 1)
    glVertex2f(-0.75, 0.50)
    glVertex2f(-1.00, 0.25)
    glVertex2f( 0.00, 0.25)
    glVertex2f(-0.25, 0.50)
    glColor3f(1,1,0)
    glVertex2f(-0.75, 0.25)
    glVertex2f(-0.75,-0.25)
    glVertex2f(-0.25,-0.25)
    glVertex2f(-0.25, 0.25)
    glEnd()

    glBegin(GL_TRIANGLES)
    glColor3f(0.2, 0.7, 0.2)
    glVertex2f(-0.25,-0.25)
    glVertex2f( 1.00,-0.25)
    glVertex2f( 0.75, 0.50)
    glEnd()


    glFlush()
    return

def main() :
    # glut 초기화
    glutInit(sys.argv)

    # glut를 이용한 윈도우 설정
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB)
    glutInitWindowSize(512,512)

    glutInitWindowPosition(100,100)
    glutCreateWindow(b"My First GL Window")

    glClearColor(0.0, 0.0, 0.25, 1.0) # rgba

    # callback 등록
    glutKeyboardFunc(myKeyboard)
    glutIdleFunc(myDisplay)
    glutDisplayFunc(myDisplay)

    # Enter main loop
    glutMainLoop()


if __name__ == "__main__" :
    main()

```