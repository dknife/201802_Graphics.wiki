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
    gluLookAt(0,0,2, 0,0,0, 0,1,0)

    glRotatef(angle, 0,1,0)
    angle += 0.1

    glClear(GL_COLOR_BUFFER_BIT)


    glColor3f(0.5, 0.5, 1.0)
    glBegin(GL_QUADS)
    # 2nd quad
    glVertex2f(-0.75,  0.75)
    glVertex2f(-0.75, -0.75)
    glVertex2f( 0.75, -0.75)
    glVertex2f( 0.75,  0.75)
    glEnd()

    glFlush()

    return

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB)
    glutInitWindowSize(1024,512)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"First GL")

    # clear color setting
    glClearColor(0, 0, 0, 1);
    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)

```