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


def drawTeapot(angle) :
    glPushMatrix()
    glTranslatef(0, 1.5, 0)
    glRotatef(angle, 1, 1, 0)
    glColor3f(1, 1, 0)
    glutSolidTeapot(1.0)
    glPopMatrix()

def drawMirror(x,y,z) :
    glColor3f(0.1, 0.1, 0.1)
    glPushMatrix()
    glTranslatef(x,y,z)
    glBegin(GL_TRIANGLES)
    glVertex3f(0,0,-1)
    glVertex3f(-1, 0, 2)
    glVertex3f(1, 0, 2)
    glEnd()
    glPopMatrix()

def myDisp ():
    global angle
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1, 0.1, 1000)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()

    gluLookAt(1,2,5, 0,0,0, 0,1,0)

    angle += 0.05

    glClear(GL_STENCIL_BUFFER_BIT)

    glStencilFunc(GL_ALWAYS, 0x1, 0x1)
    glStencilOp(GL_KEEP, GL_KEEP, GL_KEEP)
    glPushMatrix()
    drawTeapot(angle)
    glPopMatrix()

    glStencilFunc(GL_ALWAYS, 0x01, 0x01)
    glStencilOp(GL_KEEP, GL_KEEP, GL_REPLACE)
    glDepthMask(GL_FALSE)
    drawMirror(0,0,0)

    glDepthMask(1)
    glStencilFunc(GL_EQUAL, 0x1, 0x1)
    glStencilOp(GL_KEEP, GL_KEEP, GL_KEEP)
    glPushMatrix()
    glScalef(1,-1,1)
    drawTeapot(angle)
    glPopMatrix()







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
    glEnable(GL_STENCIL_TEST)


def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA | GLUT_DEPTH | GLUT_STENCIL)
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