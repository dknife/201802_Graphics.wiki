``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
angle = 0

camX = 0
camZ = 3
fovy = 45
aspRatio = 1.0

def myKeyboard(key, x, y) :
    global camX, camZ, fovy
    step = 0.1
    if key == b"w" :
        camZ -= step
    elif key == b"s" :
        camZ += step
    elif key == b"a" :
        camX -= step
    elif key == b"d" :
        camX += step
    elif key == b"," :
        fovy += 1
    elif key == b"." :
        fovy -= 1

def myReshape(w, h) :
    global fovy, aspRatio
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(fovy, aspRatio, 0.1, 100)
    glViewport(0,0,w,h)

def myDisplay():
    global angle, camX, camZ, aspRatio

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(fovy, aspRatio, 0.1, 100)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(camX,0,camZ, camX, 0, camZ-2, 0,1,0)

    glRotatef(angle, 0,1,0)
    angle += 0.01

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    d = 0.75
    glBegin(GL_QUADS)
    # top (RED)
    glColor3f(1,0,0)
    glVertex3f(-d, d, -d)
    glVertex3f(-d, d, d)
    glVertex3f(d, d, d)
    glVertex3f(d, d, -d)

    # bottom (YELLOW)
    glColor3f(1, 1, 0)
    glVertex3f(-d,-d, -d)
    glVertex3f(-d,-d, d)
    glVertex3f(d,-d, d)
    glVertex3f(d,-d, -d)

    # right (BLUE)
    glColor3f(0, 0, 1)
    glVertex3f(d, d, -d)
    glVertex3f(d, -d, -d)
    glVertex3f(d, -d, d)
    glVertex3f(d, d, d)

    # left (GREEN)
    glColor3f(0, 1, 0)
    glVertex3f(-d, d, -d)
    glVertex3f(-d, -d, -d)
    glVertex3f(-d, -d, d)
    glVertex3f(-d, d,  d)




    glEnd()
    glFlush()

    return

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(1024,512)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"First GL")

    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)

    glutKeyboardFunc(myKeyboard)
    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```