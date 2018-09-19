``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
angle = 0

def myReshape(w, h) :

    # 화면 가로세로비
    aspectRatio = float(w)/h

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, aspectRatio, 0.1, 100.0)
    glViewport(0,0, w,h)



def myDisplay():
    global angle


    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,2, 0,0,0, 0,1,0)
    glRotatef(angle, 0,1,0)
    angle += 0.01

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    d = 0.5
    glBegin(GL_QUADS)
    # top
    glColor3f(1,0,0)
    glVertex3f(-d, d, -d)
    glVertex3f(-d, d,  d)
    glVertex3f( d, d,  d)
    glVertex3f( d, d, -d)
    # left
    glColor(0,1,0)
    glVertex3f(-d, d, d)
    glVertex3f(-d,-d, d)
    glVertex3f(-d,-d,-d)
    glVertex3f(-d, d,-d)
    # bottom
    glColor(0, 0, 1)
    glVertex3f(-d,-d, -d)
    glVertex3f(-d,-d, d)
    glVertex3f(d,-d, d)
    glVertex3f(d,-d, -d)
    # right
    glColor(1, 1, 0)
    glVertex3f(d, d, d)
    glVertex3f(d, -d, d)
    glVertex3f(d, -d, -d)
    glVertex3f(d, d, -d)

    glEnd()

    glFlush()

    return

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    **glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)**
    glutInitWindowSize(512,512)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Perspective Cam")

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