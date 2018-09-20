``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
angle = 0

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 100)
    glViewport(0,0,w,h)

def myDisplay():
    global angle


    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)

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

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```