``` python

from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

angle = 0.0

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)


def myDisp ():
    global angle
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1, 0.1, 1000)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()

    gluLookAt(0,1,5, 0,0,0, 0,1,0)

    # 불투명 주전자
    glPushMatrix()
    glTranslatef(0,0,-2)
    glColor4f(0, 1, 0, 1.0)
    glutSolidTeapot(1.0)
    glPopMatrix()

    # 투명 주전자
    glRotatef(angle, 0,1,0)
    angle += 0.05
    glColor4f(1,1,0,0.5)
    glColorMask(GL_FALSE, GL_FALSE, GL_FALSE, GL_FALSE)
    glutSolidTeapot(1.0)
    glColorMask(GL_TRUE, GL_TRUE, GL_TRUE, GL_TRUE)
    glDepthFunc(GL_EQUAL)
    glutSolidTeapot(1.0)
    glDepthFunc(GL_LESS)


    glFlush()

def GLInit() :
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)

    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_COLOR_MATERIAL)

    glEnable(GL_BLEND)
    glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)

    glClearColor(0,0,0,1)


def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA | GLUT_DEPTH)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Blend")

    GLInit()

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisp)
    glutIdleFunc(myDisp)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```