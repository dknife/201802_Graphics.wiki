``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from PIL import Image
import numpy as np

tex = [0,0]
time = 0.0

def loadImage(fileName):
    img = Image.open(fileName)
    img_data = np.array(list(img.getdata()), np.uint8)
    imgW, imgH = img.size[0], img.size[1]

    return imgW, imgH, img_data

def PrepareTexture() :
    global tex

    tex= glGenTextures(2)

    glBindTexture(GL_TEXTURE_2D, tex[0])
    imgW, imgH, myImage = loadImage("texture.jpg")
    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW, imgH, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage)
    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D,GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D,GL_TEXTURE_MIN_FILTER, GL_LINEAR)


    glBindTexture(GL_TEXTURE_2D, tex[1])
    imgW, imgH, myImage = loadImage("spheremap.jpg")
    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW, imgH, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage)
    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR)

    # 2d texture 매핑을 활성화
    glEnable(GL_TEXTURE_2D)

def drawQuad(x,y,z) :
    glPushMatrix()
    glTranslatef(x,y,z)
    glBegin(GL_QUADS)
    glTexCoord2f(0,0)
    glVertex3fv([-1, 1, 0])
    glTexCoord2f(0,1)
    glVertex3fv([-1,-1, 0])
    glTexCoord2f(1,1)
    glVertex3fv([ 1,-1, 0])
    glTexCoord2f(1,0)
    glVertex3fv([ 1, 1, 0])
    glEnd()
    glPopMatrix()

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)



def myDisplay():
    global tex, time
    time += 0.001

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,4, 0,0,0, 0,1,0)

    glBindTexture(GL_TEXTURE_2D, tex[0])
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glTranslatef(time, 0,0)
    glMatrixMode(GL_MODELVIEW)
    drawQuad(-1,0,0)

    glBindTexture(GL_TEXTURE_2D, tex[1])
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glScalef(6.0, 2.0, 1.0)
    glRotatef(time*100, 1,1,1)
    glMatrixMode(GL_MODELVIEW)
    drawQuad(1,0,0)


    glFlush()

    return

def GLInit() :
    # clear color setting
    glClearColor(0, 0, 0, 1)
    PrepareTexture()
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Texture")

    GLInit()

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```